# ADR-002: JWT vs Session-based Authentication

**Data**: 2024-03-05
**Status**: Aceito

## Contexto

O sistema precisa de autenticação stateless para a API REST consumida pelo SPA React. Avaliamos dois modelos: JWT (tokens auto-contidos) e Sessions (tokens opacos com estado no servidor).

## Decisão

**Adotamos JWT com blacklist no Redis para revogação.**

## Argumentação

### Sessions (opção descartada)

Sessions armazenam o estado da sessão no servidor (em memória ou Redis) e enviam um cookie opaco ao cliente. O servidor valida consultando o store a cada request.

**Vantagens**: revogação instantânea, sem informação exposta ao cliente.
**Desvantagens para este projeto**:
- SPA React + API REST em domínios diferentes → cookies cross-origin complexos (SameSite, CORS)
- Escalar a API horizontalmente exige session affinity ou session store compartilhado
- Não é compatível com o fluxo OAuth2 PKCE que já emite JWTs do Identity Provider

### JWT (decisão)

O Identity Provider (OAuth2) já emite JWTs. Validar o JWT no Resource Server via JWKS é stateless — não requer consulta ao banco a cada request.

```
Token lifetime: 15 minutos (access token)
Refresh token: 7 dias (httpOnly cookie)
Algoritmo: RS256 (assimétrico — IDP assina, API valida com chave pública)
```

### O problema de revogação e a solução

JWTs são válidos até expirar — logout no cliente não invalida o token no servidor. Para sistemas financeiros, isso é inaceitável (ex: usuário reporta dispositivo roubado).

**Solução adotada: JWT Blacklist com Redis**

```java
// Ao fazer logout:
public void logout(String token) {
    long ttl = jwtProvider.getExpirationTime(token) - System.currentTimeMillis();
    redisTemplate.opsForValue()
        .set("jwt:blacklist:" + token, "revoked", ttl, TimeUnit.MILLISECONDS);
}

// No filtro de autenticação:
public boolean isBlacklisted(String token) {
    return redisTemplate.hasKey("jwt:blacklist:" + token);
}
```

O Redis armazena apenas tokens ativos (TTL = tempo restante do token). Após expiração natural, o Redis remove automaticamente — sem acúmulo ilimitado.

### Tradeoffs aceitos

| Aspecto | Impacto |
|---|---|
| 1 consulta Redis por request | +~1ms de latência (Redis local em produção) |
| Redis como dependency crítica | Requer alta disponibilidade (Redis Sentinel / Cluster) |
| Tokens de 15min | Janela de 15min se Redis estiver indisponível e não validar blacklist |

O tradeoff de latência (+1ms) é aceitável dado que alternativas (session store) teriam o mesmo custo e sem os benefícios de stateless scaling.

### Configuração de segurança adicional

- **Refresh token rotation**: cada uso do refresh token emite um novo refresh token e invalida o anterior (detecta roubo de refresh token)
- **Access token binding**: o JWT carrega o `client_id` e `device_fingerprint` — tokens não são portáveis entre dispositivos
- **Curto TTL de access token**: 15 minutos limita a janela de exposição mesmo sem blacklist

## Consequências

- API horizontal scaling sem session affinity — qualquer instância valida o JWT via JWKS
- Logout imediato e efetivo via blacklist Redis
- Redis é componente crítico — deve ter disponibilidade >= da API
- Refresh token rotation implementado para detectar vazamento de tokens de longa duração
