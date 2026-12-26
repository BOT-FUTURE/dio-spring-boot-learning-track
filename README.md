# DIO Spring Boot Learning Track

This repository contains a DIO Spring Boot learning track organized as incremental modules.

The track starts with architecture foundations and progressively moves through web APIs, data access, security, service integration, and AI-enabled workflows.

<img width="2752" height="1536" alt="unnamed" src="https://github.com/user-attachments/assets/a7bcbe19-4d0c-4395-8696-8c64be22764f" />

## Modules

- [`00-domain-driven-design`](00-domain-driven-design/README.md)  
  DDD foundations with a catalog domain and no web layer.
- [`01-spring-web`](01-spring-web/README.md)  
  REST API design with Spring Web and API documentation with Spring REST Docs.
- [`02-spring-data`](02-spring-data/README.md)  
  Data access in a multi-context application using MySQL, MongoDB, Redis, and PostgreSQL.
- [`03-spring-security`](03-spring-security/README.md)  
  Authentication and authorization with Spring Security in a proposal management API.
- [`04-spring-cloud-openfeign`](04-spring-cloud-openfeign/README.md)  
  External service integration (KYC/AML) using Spring Cloud OpenFeign and resilience patterns.
- [`05-spring-ai`](05-spring-ai/README.md)  
  Final project using Spring AI for speech-to-text, tool calling, and text-to-speech.

## Recommended Study Order

1. [`00-domain-driven-design`](00-domain-driven-design/README.md)
2. [`01-spring-web`](01-spring-web/README.md)
3. [`02-spring-data`](02-spring-data/README.md)
4. [`03-spring-security`](03-spring-security/README.md)
5. [`04-spring-cloud-openfeign`](04-spring-cloud-openfeign/README.md)
6. [`05-spring-ai`](05-spring-ai/README.md)

---

## Shared Architecture Guide

The sections below consolidate architecture topics that are intentionally reused across modules.

### DDD Layered Architecture

Most modules follow the same conceptual split:

```text
domain/          -> business model, invariants, contracts
application/     -> use cases, orchestration, application policies
infrastructure/  -> adapters (HTTP, persistence, external clients, framework glue)
```

Why this matters:

- `domain` stays focused on business language and rules, not framework details.
- `application` coordinates domain behavior for specific user/business actions.
- `infrastructure` can change (database, web transport, external APIs) without forcing core business rewrites.

This separation reduces coupling and supports long-term maintainability.

### Java Class vs Java Record in Domain Modeling

A practical guideline used across the track:

- Use `class` for entities/aggregates that have identity and may evolve behavior over time.
- Use `record` for immutable value objects and DTO-style transport models.

Design trade-offs:

- `class` supports richer lifecycle behavior and controlled mutation.
- `record` reduces boilerplate and makes immutability explicit.

This distinction improves code intent and keeps domain concepts clearer.

### Strong Typed Identifiers

Instead of passing raw primitives (`UUID`, `String`) everywhere, modules wrap identifiers in explicit types such as `BookId`, `TaskId`, `ProposalId`, and `TransactionId`.

Benefits:

- Better compile-time safety (fewer accidental ID mix-ups).
- More expressive signatures (`findById(TaskId id)` communicates intent).
- Cleaner evolution path for ID rules and validation.

### Repository Pattern

The repository contract belongs to the business side, while technology-specific implementations stay in infrastructure.

Pattern used in this repository:

- Domain contract: `XxxRepository` in `domain/`.
- Adapter implementation: JPA/in-memory/etc. in `infrastructure/`.

Architectural impact:

- Business logic depends on abstractions, not persistence frameworks.
- Switching storage technology becomes an adapter change, not a domain rewrite.
- Unit testing use cases becomes simpler with fake/mock repositories.

### Use Cases and Clean Architecture

Each use case models one business capability (for example, create task, list proposals, analyze company risk).

Common flow:

1. Controller/listener receives an external request.
2. It calls one application use case.
3. The use case orchestrates domain objects and repository/gateway contracts.
4. Infrastructure adapters handle persistence or external integrations.

Why this is important:

- Strong single-responsibility boundaries.
- Easier testability and refactoring.
- Better readability of business workflows.

### Docker Compose Support in Development

Several modules include `compose.yml` and Spring Boot Docker Compose support.

Typical local development role:

- Start required infra services (database/cache/message dependencies).
- Keep local setup reproducible for all students.
- Reduce onboarding friction by standardizing environment dependencies.

Note: exact behavior can vary by module configuration and runtime profile.

---

## Quick Start

Choose a module and run its local instructions:

```bash
cd 01-spring-web
./gradlew test
```

For module-specific details, always check each module README from the links above.

---

## Minha entrega — API Inteligente de Reconhecimento de Fala com IA e Java (Bootcamp Itaú - Java com IA)

Fork do repositório oficial da DIO para o desafio final do bootcamp. O foco da minha evolução foi o módulo `05-spring-ai`: uma API de orçamento inteligente que recebe áudio, transcreve para texto, interpreta a intenção com IA e executa funções reais da aplicação.

### O que o projeto faz
- Recebe um arquivo de áudio enviado pelo cliente (endpoint de transcrição);
- Transforma o áudio em texto com a Transcription API do Spring AI;
- Usa `ChatModel`/`ChatClient` para entender a intenção do comando;
- Executa funções reais via Tool Calling (criar ou consultar transações financeiras);
- Persiste os dados (banco configurado com Docker) e expõe endpoints REST (`TransactionController`);
- Gera resposta final para a pessoa usuária, inclusive com síntese de voz (Speech API / Text-to-Speech).

### Como executar
1. Entre no módulo do projeto final: `cd 05-spring-ai`;
2. Siga as instruções do README desse módulo (variáveis de ambiente da chave de IA e serviços do Docker Compose);
3. Suba a infraestrutura com Docker e execute a aplicação Spring Boot (por exemplo, `./gradlew bootRun`, conforme o módulo);
4. Teste o fluxo principal: envie um áudio para o endpoint de transcrição, confira o texto transcrito, a intenção interpretada e a transação criada/consultada na resposta.

### Melhoria/evolução documentada nesta entrega
Documentação do fluxo completo voz -> texto -> intenção -> Tool Calling -> persistência -> resposta, com o roteiro de execução e teste acima, para deixar a entrega reproduzível e auditável. Ideias de evolução registradas a partir do Roadmap: novos tipos de consulta financeira, validações antes de salvar uma transação, novas ferramentas de Tool Calling e testes dos fluxos principais.

### Tecnologias utilizadas
Java, Spring Boot, Spring AI (ChatModel, ChatClient, Tool Calling, Transcription API e Speech API), APIs REST, persistência com Docker e Gradle.

### O que aprendi
Como conectar IA a uma aplicação Java real sem perder a arquitetura: separar transcrição, interpretação, execução de ferramentas e persistência; tratar o áudio como entrada de um fluxo de negócio (orçamento/transações); e evoluir a API com auditoria e roadmap, em vez de apenas chamar um modelo de linguagem isolado.
