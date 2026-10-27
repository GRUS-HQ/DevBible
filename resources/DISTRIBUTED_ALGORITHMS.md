# Algoritmos e Estruturas de Sistemas Distribuídos

12 algoritmos e estruturas que aparecem por trás de sistemas reais, agrupados pela função que desempenham. Para cada um: o problema que resolve, como funciona, o trade-off e onde aparece em produção.

> Regra de ouro: saber o nome vale pouco. Interessa saber o problema, o mecanismo e o custo.

---

## Índice

### Distribuir

- [1. Consistent Hashing](#1-consistent-hashing)
- [2. Gossip Protocol](#2-gossip-protocol)
- [3. Snowflake ID](#3-snowflake-id)

### Armazenar

- [4. LSM Tree](#4-lsm-tree)
- [5. Write-Ahead Log](#5-write-ahead-log)
- [6. Inverted Index](#6-inverted-index)

### Verificar

- [7. Bloom Filter](#7-bloom-filter)
- [8. Count-Min Sketch](#8-count-min-sketch)
- [9. Merkle Tree](#9-merkle-tree)

### Concordar

- [10. Raft](#10-raft)
- [11. Vector Clocks](#11-vector-clocks)
- [12. Two-Phase Commit](#12-two-phase-commit)

---

## 1. Consistent Hashing

**Problema:** distribuir chaves por N nós sem remapear tudo quando N muda.
**Como funciona:** nós e chaves são posicionados num anel de hash; cada chave pertence ao próximo nó no sentido horário. Adicionar um nó move apenas ~1/N das chaves.
**Trade-off:** a distribuição pode ficar desigual; resolve-se com *virtual nodes*. Rebalanceamento não é instantâneo.
**Em produção:** DynamoDB, Cassandra.

---

## 2. Gossip Protocol

**Problema:** um cluster grande precisa de saber quem está vivo sem depender de um nó central.
**Como funciona:** cada nó troca estado com pares aleatórios periodicamente; a informação propaga-se de forma exponencial até toda a malha convergir.
**Trade-off:** convergência eventual (não instantânea), tráfego de rede extra e estado temporariamente divergente.
**Em produção:** Cassandra, Consul.

---

## 3. Snowflake ID

**Problema:** gerar IDs únicos e ordenáveis por tempo sem coordenação central.
**Como funciona:** um inteiro de 64 bits combina timestamp, ID da máquina e número de sequência.
**Trade-off:** depende de relógios minimamente sincronizados; *clock skew* pode quebrar a ordenação ou gerar duplicados.
**Em produção:** X (Twitter), Discord.

---

## 4. LSM Tree

**Problema:** cargas de escrita pesadas, onde uma B-tree paga *random I/O* em cada inserção.
**Como funciona:** escritas vão para uma *memtable* em RAM e são descarregadas em SSTables ordenadas; leituras procuram na memtable e nas SSTables; *compaction* consolida ficheiros.
**Trade-off:** leituras mais caras (vários ficheiros a consultar) e *write amplification* na compaction.
**Em produção:** RocksDB, Cassandra.

---

## 5. Write-Ahead Log

**Problema:** um crash a meio de uma escrita pode deixar dados corrompidos ou perder alterações.
**Como funciona:** a intenção é escrita primeiro no log (com `fsync`); só depois é aplicada. Ao reiniciar, o log é reproduzido.
**Trade-off:** I/O extra por escrita e crescimento do log até ao checkpoint.
**Em produção:** PostgreSQL, MySQL (InnoDB).

---

## 6. Inverted Index

**Problema:** procurar por termos em milhões de documentos sem varrer todos.
**Como funciona:** mapeia cada termo para a lista de documentos (e posições) que o contêm.
**Trade-off:** índice grande e caro de atualizar; tokenização e *analyzers* adicionam complexidade.
**Em produção:** Elasticsearch, Lucene.

---

## 7. Bloom Filter

**Problema:** evitar leituras em disco para chaves que garantidamente não existem.
**Como funciona:** um *bit array* com k funções de hash. "Não está" é certo; "está" pode ser falso positivo.
**Trade-off:** falsos positivos e impossibilidade de remover elementos (sem variantes *counting*).
**Em produção:** Cassandra, HBase.

---

## 8. Count-Min Sketch

**Problema:** contar frequências em streams enormes com memória limitada.
**Como funciona:** matriz de contadores indexada por várias funções de hash; devolve uma sobre-estimativa da contagem.
**Trade-off:** erro apenas por excesso e sem lista exata dos itens; não substitui contagens exatas.
**Em produção:** deteção de *heavy hitters* e tópicos em tendência.

---

## 9. Merkle Tree

**Problema:** comparar réplicas grandes sem transferir todos os dados.
**Como funciona:** as folhas são hashes dos dados e os nós pais combinam os hashes; comparam-se as raízes e desce-se apenas pelos ramos divergentes.
**Trade-off:** custo de manter a árvore; brilha em dados imutáveis ou *append-only*.
**Em produção:** Dynamo, Git.

---

## 10. Raft

**Problema:** replicar um log e manter os nós de acordo, tolerando falhas.
**Como funciona:** um líder é eleito por maioria; recebe escritas, replica-as e faz commit quando a maioria confirma. Termos e *heartbeats* gerem eleições.
**Trade-off:** exige maioria para progredir e o líder é o gargalo das escritas.
**Em produção:** etcd, Consul.

---

## 11. Vector Clocks

**Problema:** determinar a causalidade entre escritas concorrentes sem um relógio global.
**Como funciona:** cada nó mantém um vetor de contadores; a comparação parcial indica "antes", "depois" ou "concorrente".
**Trade-off:** os metadados crescem com o número de nós e os conflitos têm de ser resolvidos pela aplicação.
**Em produção:** Riak, Dynamo original.

---

## 12. Two-Phase Commit

**Problema:** garantir que vários nós fazem commit ou abortam em conjunto.
**Como funciona:** o coordenador pede *prepare* a todos (fase 1); se todos responderem OK, envia *commit* (fase 2).
**Trade-off:** bloqueia se o coordenador falhar, adiciona latência e não lida bem com partições.
**Em produção:** Spanner, transações XA.

---

## Ver também

- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — fundamentos (CAP, caching, filas, idempotência)
- [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_PATTERNS.md) — padrões de arquitetura (Saga, CQRS, Outbox)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — camadas, MVC e microserviços

---

**Fonte:** adaptado do post "12 System Design Algorithms in Production" de Arslan Ahmad (DesignGurus.io).
