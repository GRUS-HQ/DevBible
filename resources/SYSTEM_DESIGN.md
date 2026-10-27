# System Design

Conceitos essenciais de arquitetura de sistemas distribuídos e escalabilidade que todo o engenheiro backend deve conhecer antes de se considerar um desenvolvedor de backend completo.

---

## Índice

- [Scalability](#1-scalability)
- [CAP Theorem](#2-cap-theorem)
- [Consistent Hashing](#3-consistent-hashing)
- [Back of the Envelope Estimation](#4-back-of-the-envelope-estimation)
- [Load Balancing Algorithms](#5-load-balancing-algorithms)
- [Caching Strategies](#6-caching-strategies)
- [Cache Invalidation](#7-cache-invalidation)
- [Content Delivery Network](#8-content-delivery-network)
- [SQL vs NoSQL](#9-sql-vs-nosql)
- [Indexing](#10-indexing)
- [Read Replicas](#11-read-replicas)
- [Sharding](#12-sharding)
- [Rate Limiting](#13-rate-limiting)
- [API Gateways](#14-api-gateways)
- [Message Queues](#15-message-queues)
- [Idempotency](#16-idempotency)
- [WebSockets](#17-websockets)
- [Circuit Breaker Pattern](#18-circuit-breaker-pattern)
- [SAGA Pattern](#19-saga-pattern)
- [Distributed Tracing](#20-distributed-tracing)

---

## 1. Scalability

Capacidade de um sistema de lidar com um aumento de carga (tráfego, dados, utilizadores) sem perda de desempenho.

[Referência](https://lnkd.in/g-rawbgj)

---

## 2. CAP Theorem

Teorema que define que um sistema distribuído pode garantir apenas duas das três propriedades: Consistency, Availability, Partition Tolerance.

[Referência](https://lnkd.in/g4nzXZzJ)

---

## 3. Consistent Hashing

Algoritmo de distribuição de dados que minimiza o realocamento quando nodes são adicionados ou removidos do cluster.

[Referência](https://lnkd.in/gpAa5cpZ)

---

## 4. Back of the Envelope Estimation

Técnica de estimativa rápida para calcular recursos necessários (CPU, memória, armazenamento, largura de banda) sem cálculos detalhados.

[Referência](https://lnkd.in/gyFUGRpz)

---

## 5. Load Balancing Algorithms

Algoritmos para distribuir tráfego entre múltiplos servidores: Round Robin, Least Connections, IP Hash, etc.

[Referência](https://lnkd.in/gVm9aEB4)

---

## 6. Caching Strategies

Estratégias para armazenar dados em cache: Cache-Aside, Read-Through, Write-Through, Write-Back, Write-Around.

[Referência](https://lnkd.in/gqmz4fAW)

---

## 7. Cache Invalidation

Métodos para garantir que o cache permanece consistente com a fonte de dados: TTL, Event-based, Write-through, etc.

[Referência](https://lnkd.in/gb2TeqSU)

---

## 8. Content Delivery Network

Rede de servidores distribuídos geograficamente para entregar conteúdo com baixa latência e alta disponibilidade.

[Referência](https://lnkd.in/gwc7Z8Pe)

---

## 9. SQL vs NoSQL

Comparação entre bases de dados relacionais (SQL) e não-relacionais (NoSQL) e quando usar cada uma.

[Referência](https://lnkd.in/gWA5NJ6J)

---

## 10. Indexing

Estruturas de dados para acelerar consultas em bases de dados, com trade-offs entre leitura e escrita.

[Referência](https://lnkd.in/gymkMuJe)

---

## 11. Read Replicas

Cópias de leitura da base de dados principal para distribuir carga de leitura e melhorar disponibilidade.

[Referência](https://lnkd.in/gGKedjBg)

---

## 12. Sharding

Técnica de particionamento horizontal de dados em múltiplas bases de dados para escalar escrita e armazenamento.

[Referência](https://lnkd.in/gAr9ZHj4)

---

## 13. Rate Limiting

Mecanismo para controlar a taxa de pedidos que um cliente pode fazer, de forma a proteger o sistema de abuso e sobrecarga.

[Referência](https://lnkd.in/gpFX4W2W)

---

## 14. API Gateways

Ponto de entrada único para múltiplos microserviços, que centraliza routing, autenticação, rate limiting e logging.

[Referência](https://lnkd.in/g4b_yfUx)

---

## 15. Message Queues

Sistemas de mensageria assíncrona para desacoplar serviços e garantir processamento fiável de tarefas.

[Referência](https://lnkd.in/gZzJQGHq)

---

## 16. Idempotency

Propriedade de uma operação que produz o mesmo resultado quando executada múltiplas vezes, crucial para retry logic.

[Referência](https://lnkd.in/g8UbCQtj)

---

## 17. WebSockets

Protocolo de comunicação bidirecional em tempo real entre cliente e servidor, ideal para apps com atualizações live.

[Referência](https://lnkd.in/g-sZagjA)

---

## 18. Circuit Breaker Pattern

Padrão para prevenir falhas em cascata em sistemas distribuídos: deixa de chamar serviços que estão a falhar.

[Referência](https://lnkd.in/g6wBRm_w)

---

## 19. SAGA Pattern

Padrão para gerir transações distribuídas através de uma sequência de transações locais com compensação em caso de falha.

[Referência](https://lnkd.in/gpNvSVEq)

---

## 20. Distributed Tracing

Técnica para rastrear e monitorizar pedidos através de múltiplos serviços em arquiteturas de microserviços.

[Referência](https://lnkd.in/g_YT658a)

---

## Ver também

- [DISTRIBUTED_ALGORITHMS.md](./DISTRIBUTED_ALGORITHMS.md) — algoritmos e estruturas por trás destes conceitos (Raft, LSM, Bloom filter, etc.)
- [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_PATTERNS.md) — padrões de arquitetura distribuída
- [ARCHITECTURE.md](./ARCHITECTURE.md) — camadas, MVC e microserviços

---

**Nota:** Estes tópicos são fundamentais para entender como sistemas reais se mantêm operacionais sob carga e como desenhar arquiteturas escaláveis. Revê-los antes de entrevistas de system design é altamente recomendado.
