# Architecture — FullStack FinTech App

## Visão Geral

O sistema é dividido em dois artefatos deployáveis independentes: um backend Spring Boot com Clean Architecture e um frontend React SPA. A separação permite escalar, deployar e testar cada camada de forma autônoma, mantendo um contrato bem definido via OpenAPI.

## C4 Model

### Nível 1 — Contexto do Sistema

```mermaid
C4Context
    title Context — FullStack FinTech App

    Person(user, "Cliente Correntista", "Acessa o sistema via browser para realizar pagamentos e consultar extrato")
    Person(admin, "Operador Financeiro", "Monitora transações e gerencia contas via dashboard administrativo")

    System(app, "FinTech Payment System", "Permite realizar pagamentos, consultar extrato e monitorar transações em tempo real")

    System_Ext(oauth, "OAuth2 Provider", "Provedora de identidade (ex: Keycloak, Google Workspace)")
    System_Ext(psp, "Payment Service Provider", "Gateway de pagamento externo para liquidação financeira")

    Rel(user, app, "Realiza pagamentos, consulta extrato", "HTTPS/Browser")
    Rel(admin, app, "Monitora transações", "HTTPS/Browser")
    Rel(app, oauth, "Delega autenticação", "OAuth2 PKCE")
    Rel(app, psp, "Liquida transações", "HTTPS/mTLS")
```

### Nível 2 — Containers

```mermaid
C4Container
    title Containers — FullStack FinTech App

    Person(user, "Cliente")

    Container(spa, "React SPA", "React 18, TypeScript, Vite", "Interface web: dashboard, pagamentos, autenticação")
    Container(api, "Spring Boot API", "Java 21, Spring Boot 3.2", "Backend REST: regras de negócio, segurança, persistência")
    ContainerDb(pg, "PostgreSQL 16", "Relational DB", "Contas, pagamentos, transações, audit log")
    ContainerDb(redis, "Redis 7", "Cache / Session Store", "JWT blacklist, rate limiting, idempotency keys")
    System_Ext(oauth, "OAuth2 Provider", "Keycloak / Google")
    System_Ext(psp, "Payment Gateway", "Stripe / Cielo")

    Rel(user, spa, "Usa", "HTTPS")
    Rel(spa, oauth, "Login PKCE", "HTTPS redirect")
    Rel(spa, api, "Chamadas REST + SSE", "HTTPS + Bearer JWT")
    Rel(api, pg, "Leitura/escrita", "JDBC async")
    Rel(api, redis, "Cache, rate limit, idempotência", "Redis protocol")
    Rel(api, oauth, "Valida JWT (JWKS)", "HTTPS")
    Rel(api, psp, "Liquida pagamento", "HTTPS/mTLS")
```

### Nível 3 — Componentes (Backend)

```mermaid
C4Component
    title Components — Spring Boot Backend

    Container_Boundary(api, "Spring Boot API") {
        Component(ctrl, "PaymentController", "Spring MVC @RestController", "Recebe requests REST, valida input, retorna responses padronizados")
        Component(sec, "SecurityConfig", "Spring Security", "Resource Server OAuth2, JWT validation, CORS, rate limiting filter")
        Component(uc, "ProcessPaymentUseCase", "Application Service", "Orquestra regras de negócio: validação, idempotência, persistência, notificação")
        Component(domain, "Payment / Account", "Domain Entities", "Entidades ricas com invariantes de negócio encapsuladas")
        Component(repo, "PaymentRepository", "Spring Data JPA", "Persistência com PostgreSQL; queries otimizadas por índice")
        Component(cache, "IdempotencyService", "Spring + Redis", "Verifica e armazena chaves de idempotência para operações financeiras")
        Component(events, "DomainEventPublisher", "Spring Events", "Publica eventos internos (PaymentProcessed) para SSE e audit log")
        Component(sse, "PaymentSSEController", "Spring MVC SSE", "Stream de eventos em tempo real para o dashboard React")
    }

    Rel(ctrl, sec, "Passa por filtros")
    Rel(ctrl, uc, "Delega")
    Rel(uc, domain, "Usa entidades")
    Rel(uc, repo, "Persiste")
    Rel(uc, cache, "Verifica idempotência")
    Rel(uc, events, "Publica evento")
    Rel(events, sse, "Notifica stream")
```

## Fluxo de Autenticação (OAuth2 PKCE)

```mermaid
sequenceDiagram
    participant U as Browser (React)
    participant API as Spring Boot API
    participant IDP as OAuth2 Provider

    U->>U: Gera code_verifier + code_challenge (PKCE)
    U->>IDP: GET /authorize?response_type=code&code_challenge=...
    IDP->>U: Redirect com authorization_code
    U->>IDP: POST /token {code, code_verifier}
    IDP-->>U: access_token (JWT) + refresh_token
    U->>API: GET /api/v1/accounts Authorization: Bearer {jwt}
    API->>IDP: GET /jwks (cached 5min)
    API->>API: Valida assinatura JWT + claims
    API-->>U: 200 OK {accounts}
```

## Fluxo de Pagamento com Idempotência

```mermaid
sequenceDiagram
    participant U as React SPA
    participant API as Spring Boot
    participant REDIS as Redis
    participant DB as PostgreSQL
    participant PSP as Payment Gateway

    U->>API: POST /api/v1/payments\nX-Idempotency-Key: uuid-abc
    API->>REDIS: GET idempotency:uuid-abc
    alt Chave já existe (retry)
        REDIS-->>API: {status: COMPLETED, paymentId: ...}
        API-->>U: 200 OK (resposta cacheada)
    else Chave nova
        REDIS->>REDIS: SET idempotency:uuid-abc PROCESSING (TTL 24h)
        API->>DB: BEGIN TRANSACTION
        API->>DB: INSERT payment (status=PENDING)
        API->>PSP: POST /charge {amount, token}
        PSP-->>API: {chargeId, status: approved}
        API->>DB: UPDATE payment SET status=COMPLETED
        API->>DB: INSERT audit_log
        API->>DB: COMMIT
        API->>REDIS: SET idempotency:uuid-abc {status: COMPLETED}
        API-->>U: 201 Created {paymentId}
    end
```

## Decisões de Design

### Clean Architecture no backend

A regra central: **dependências sempre apontam para dentro** (domain). O domain não conhece Spring, JPA ou Redis — apenas entidades e interfaces. Isso permite:

- Testar use cases com mocks simples, sem banco de dados
- Trocar JPA por outro ORM sem tocar em regras de negócio
- Testar domínio em millisegundos (sem I/O)

### Idempotência via Redis

Operações financeiras devem ser seguras para retry. Cada requisição de pagamento carrega um `X-Idempotency-Key` UUID. O backend armazena a resposta por 24h no Redis. Retries com a mesma chave recebem a resposta original sem reprocessamento.

### JWT Blacklist no Redis

Ao fazer logout, o JWT é adicionado a uma blacklist no Redis (TTL = tempo restante de validade do token). O filtro de segurança consulta a blacklist em cada request. Isso soluciona o problema clássico de JWTs não poderem ser revogados antes da expiração.

### Server-Sent Events para dashboard em tempo real

O dashboard usa SSE (unidirecional, HTTP/1.1 compatível) ao invés de WebSocket — suficiente para notificações do servidor para o cliente. Mais simples de implementar, escalar (via proxy HTTP convencional) e lidar com reconexão automática.

## Estrutura de Pacotes (Backend)

```
src/main/java/com/lucasgeek/fintech/
  domain/
    model/          # Payment, Account, Transaction, Money (value object)
    port/
      inbound/      # UseCase interfaces (ProcessPaymentUseCase)
      outbound/     # Repository interfaces, PaymentGatewayPort
    exception/      # InsufficientFundsException, DuplicatePaymentException
  application/
    usecase/        # ProcessPaymentUseCaseImpl, GetStatementUseCaseImpl
    dto/            # PaymentRequest, PaymentResponse, StatementDTO
    service/        # FraudCheckService, NotificationService
  infrastructure/
    persistence/    # PaymentJpaRepository, AccountJpaRepository, entidades ORM
    cache/          # RedisIdempotencyService, JwtBlacklistService
    security/       # JwtAuthFilter, SecurityConfig, OAuth2ResourceServerConfig
    gateway/        # StripePaymentGateway, PaymentGatewayPort impl
  presentation/
    controller/     # PaymentController, AccountController, AuthController
    sse/            # PaymentSSEController
    advice/         # GlobalExceptionHandler (Problem Details RFC 7807)
    filter/         # RateLimitFilter
```
