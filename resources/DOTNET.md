# .NET Developer Growth Path

O que esperar e o que aprender em cada fase da carreira com .NET.

## Índice

- [Júnior (0-2 anos)](#júnior-0-2-anos)
- [Pleno / Middle (2-5 anos)](#pleno--middle-2-5-anos)
- [Sénior (5-8 anos)](#sénior-5-8-anos)
- [Arquiteto (8+ anos)](#arquiteto-8-anos)
- [Ferramentas e Tecnologias Chave](#ferramentas-e-tecnologias-chave)

## Júnior (0-2 anos)
Foco em dominar a linguagem e os fundamentos.
- C# em profundidade e Programação Orientada a Objetos (OOP)
- Coleções e LINQ
- `async`/`await`
- Tratamento de exceções
- Construção de APIs (Controllers ou Minimal APIs)
- EF Core e SQL
- Configuração e Injeção de Dependências (DI)
- Validação e mapeamento
- Git, debugging e leitura de logs
- Ler código que não escreveste

## Pleno / Middle (2-5 anos)
Foco em performance, arquitetura e qualidade de código.
- `IQueryable` vs `IEnumerable`
- Cancellation tokens e deadlocks
- Relações no EF Core e performance de queries
- Índices SQL e planos de execução
- SOLID e padrões de design comuns
- Arquitetura em camadas (Clean Architecture ou Vertical Slice)
- Autenticação e autorização
- Middleware, filtros e validação
- Ciclos de vida (lifetimes) da Injeção de Dependências
- Caching e background jobs
- Logging estruturado
- Testes de integração e Docker

## Sénior (5-8 anos)
Foco em produção, trade-offs e sistemas distribuídos.
- Profiling de performance e memória
- Concorrência e thread safety
- Mensageria com RabbitMQ, Kafka ou Azure Service Bus
- Retries, timeouts e circuit breakers
- Observabilidade com OpenTelemetry
- CQRS e padrões orientados a eventos
- Transações e conflitos de concorrência
- Segurança: OWASP e gestão de segredos
- CI/CD e deploy na cloud
- Monólitos modulares e padrões táticos de DDD
- Code reviews e mentoria

## Arquiteto (8+ anos)
Foco em decisões de alto nível e visão de negócio.
- Desenho de sistemas para escala e fiabilidade
- Monólito vs Monólito Modular vs Microserviços
- Bounded contexts e mapeamento de contexto (DDD)
- Consistência, idempotência e sagas
- Requisitos não-funcionais
- ADRs (Architecture Decision Records) e diagramas C4
- Planos de migração e modernização
- Trade-offs de custos na cloud
- Lei de Conway e topologias de equipas
- Explicar trade-offs técnicos para o negócio

## Ferramentas e Tecnologias Chave
- **Cloud:** Microsoft Azure, AWS, Google Cloud
- **Contentores:** Docker, Kubernetes, .NET Aspire
- **Bases de Dados:** EF Core / Dapper, PostgreSQL, SQL Server, Redis
- **Mensageria:** RabbitMQ, Kafka, Azure Service Bus, MassTransit
- **Bibliotecas Core:** Polly, FluentValidation, SignalR, Quartz.NET
- **Observabilidade:** OpenTelemetry, Grafana, Prometheus, Datadog
- **Testes:** xUnit, Testcontainers, Playwright
- **CI/CD:** GitHub Actions, Azure DevOps, GitLab CI/CD, TeamCity
