# Architecture Patterns

Padrões de arquitetura organizados por nível de experiência. Complementa [ARCHITECTURE.md](./ARCHITECTURE.md), [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_PATTERNS.md) e [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md).

## Índice

- [Júnior — estrutura e fluxo](#júnior--estrutura-e-fluxo)
- [Médio — ligar partes e manter a correr](#médio--ligar-partes-e-manter-a-correr)
- [Sénior — trade-offs e consequências](#sénior--trade-offs-e-consequências)
- [Evolução típica](#evolução-típica)

## Júnior — estrutura e fluxo

Padrões que ensinam estrutura e fluxo de dados.

1. **Monolith** — um deployable, fácil de construir e depurar
2. **Client-Server** — a API é o contrato entre os dois
3. **Layered Architecture** — UI, Application, Domain, Infrastructure
4. **Vertical Slice** — todo o código de uma feature vive junto
5. **CRUD** — base da maioria dos sistemas de negócio
6. **Request-Response** — chamadas HTTP simples, fáceis de rastrear

## Médio — ligar partes e manter a correr

Padrões que ligam partes de um sistema e o mantêm a correr.

1. **Modular Monolith** — fronteiras claras entre módulos, um deployable
2. **API Gateway** — ponto único de entrada para routing, auth, rate limit
3. **Event-Driven Architecture** — serviços comunicam por eventos assíncronos
4. **Publish/Subscribe** — um evento, muitos consumidores
5. **Point-to-Point Queues** — uma mensagem, um consumidor, entrega fiável
6. **Outbox Pattern** — guardar dados e evento na mesma transação
7. **CQRS** — separar modelos de leitura e escrita quando a carga difere
8. **Read Replicas** — escalar leituras e melhorar disponibilidade
9. **Circuit Breaker** — parar de chamar um serviço que falha repetidamente
10. **Retry with Backoff** — recuperar de falhas curtas de rede
11. **Cache-Aside** — ler da cache, com fallback para a base de dados
12. **Idempotency** — o mesmo pedido duas vezes dá um resultado

## Sénior — trade-offs e consequências

Padrões onde o custo e o benefício têm de ser pesados.

1. **Strangler Fig** — substituir um sistema legado peça a peça
2. **Saga** — transações distribuídas com passos de compensação
3. **Event Sourcing** — guardar cada alteração como um evento
4. **Anti-Corruption Layer** — manter modelos externos fora do domínio
5. **Backend for Frontend** — uma API moldada a cada cliente
6. **Sidecar** — logging, segurança e rede fora do código da app
7. **Service Discovery** — serviços encontram-se entre si à escala
8. **Sharding** — dividir dados para escalar escritas
9. **Replication vs Sharding** — consistência vs disponibilidade, latência vs correção
10. **Quando NÃO usar um padrão** — microserviços cedo demais, CQRS sem necessidade
11. **Caminhos de evolução** — Monolith -> Modular Monolith -> Microservices

## Evolução típica

Monolith -> Modular Monolith -> Microservices

A maioria dos sistemas não precisa de microserviços. Começa simples, extrai módulos com fronteiras claras, e só divide em serviços quando houver uma razão concreta (escala, equipas, deploys independentes).

## Ver também

- [ARCHITECTURE.md](./ARCHITECTURE.md) — camadas, MVC, microserviços
- [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_PATTERNS.md) — 12 padrões de sistemas distribuídos
- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — fundamentos de escalabilidade
