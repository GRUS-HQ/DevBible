# Padrões de Sistemas Distribuídos

12 padrões que aparecem com frequência em entrevistas de arquitetura e em sistemas reais. Para cada um: o que é, quando usar e qual o custo (trade-off).

> Regra de ouro: nenhum padrão é gratuito. Saber dizer **quando não usar** vale tanto como saber quando usar.

---

## Índice

- [1. API Gateway](#1-api-gateway)
- [2. Service Discovery](#2-service-discovery)
- [3. Point-to-Point Async](#3-point-to-point-async)
- [4. Publish/Subscribe](#4-publishsubscribe)
- [5. Outbox Pattern](#5-outbox-pattern)
- [6. Saga Pattern](#6-saga-pattern)
- [7. CQRS](#7-cqrs)
- [8. Sharding](#8-sharding)
- [9. Replication](#9-replication)
- [10. Sidecar Pattern](#10-sidecar-pattern)
- [11. Strangler Fig Pattern](#11-strangler-fig-pattern)
- [12. Anti-Corruption Layer](#12-anti-corruption-layer)

---

## 1. API Gateway

Ponto de entrada único entre os clientes e os serviços internos. Faz routing, autenticação, rate limiting e logging.

**Usar quando:** vários serviços precisam de ser expostos através de um único URL.
**Trade-off:** é um ponto único de falha e pode tornar-se um gargalo; exige redundância.

---

## 2. Service Discovery

Os serviços registam-se num registry e encontram-se uns aos outros por nome, em vez de terem IPs fixos no código.

**Usar quando:** o número de instâncias muda (autoscaling) e os IPs são dinâmicos.
**Trade-off:** mais uma peça de infraestrutura para manter; o registry tem de ser altamente disponível.

---

## 3. Point-to-Point Async

Um serviço envia uma mensagem para uma fila e um único consumidor a processa ao seu próprio ritmo.

**Usar quando:** há tarefas em background ou picos de tráfego que não devem bloquear o pedido original.
**Trade-off:** processamento eventual; é preciso lidar com duplicados (idempotência) e mensagens mortas.

---

## 4. Publish/Subscribe

Um publisher publica um evento num broker e vários subscribers reagem de forma independente.

**Usar quando:** um evento deve desencadear trabalho em vários serviços (ex.: `OrderPlaced` → email, stock, faturação).
**Trade-off:** difícil saber quem consome o quê; o contrato do evento passa a ser uma API pública.

---

## 5. Outbox Pattern

O evento é gravado numa tabela *outbox* na **mesma transação** que altera os dados. Um worker publica-o depois.

**Usar quando:** perder um evento não é uma opção (ex.: pagamentos).
**Trade-off:** latência extra e complexidade de limpeza da tabela; o consumidor tem de ser idempotente.

---

## 6. Saga Pattern

Divide uma transação distribuída em transações locais. Se um passo falha, executam-se ações de compensação para desfazer os anteriores.

**Usar quando:** o processo atravessa vários serviços (ex.: encomenda → pagamento → envio).
**Trade-off:** não há isolamento ACID; o estado intermédio é visível e as compensações têm de ser desenhadas.

---

## 7. CQRS

Separa os modelos de escrita (commands) dos modelos de leitura (queries).

**Usar quando:** leituras e escritas têm cargas ou formatos muito diferentes.
**Trade-off:** dois modelos para manter e consistência eventual entre eles.

---

## 8. Sharding

Divide os dados horizontalmente por uma *shard key* por várias bases de dados.

**Usar quando:** uma única base de dados já não aguenta o volume ou a carga de escrita.
**Trade-off:** consultas entre shards tornam-se caras e re-sharding é doloroso; escolher bem a chave é crítico.

---

## 9. Replication

Cópias dos dados em vários nós. O primário recebe escritas, as réplicas servem leituras.

**Usar quando:** precisas de alta disponibilidade ou de mais capacidade de leitura.
**Trade-off:** replicação é assíncrona por defeito (dados desatualizados nas réplicas) e há conflitos a resolver.

---

## 10. Sidecar Pattern

Um contentor auxiliar ao lado da aplicação (logging, monitoring, proxy de rede, service mesh).

**Usar quando:** serviços em linguagens diferentes precisam das mesmas funcionalidades de infraestrutura.
**Trade-off:** mais recursos consumidos e mais peças para operar.

---

## 11. Strangler Fig Pattern

Substitui um sistema legado peça por peça: o novo sistema fica à frente do antigo até o antigo poder ser desligado.

**Usar quando:** uma reescrita total (big bang) é demasiado arriscada.
**Trade-off:** durante a migração convivem dois sistemas; é preciso routing e sincronização de dados.

---

## 12. Anti-Corruption Layer

Camada de tradução entre o teu domínio e um sistema externo ou legado.

**Usar quando:** um modelo de terceiros ou legado ameaça infiltrar-se no teu domínio.
**Trade-off:** código de mapeamento extra e um ponto de manutenção sempre que o externo muda.

---

## Ver também

- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — fundamentos (CAP, caching, filas, idempotência)
- [DISTRIBUTED_ALGORITHMS.md](./DISTRIBUTED_ALGORITHMS.md) — algoritmos e estruturas (consistent hashing, Raft, LSMT, Bloom filter, etc.)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — camadas, MVC e microserviços
- [PROJECTS.md](./PROJECTS.md) — projetos onde aplicar estes padrões
