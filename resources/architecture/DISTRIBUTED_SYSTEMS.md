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
- [DISTRIBUTED_ALGORITHMS.md](./DISTRIBUTED_SYSTEMS.md) — algoritmos e estruturas (consistent hashing, Raft, LSMT, Bloom filter, etc.)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — camadas, MVC e microserviços
- [PROJECTS.md](../career/PROJECTS.md) — projetos onde aplicar estes padrões


---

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
- [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_SYSTEMS.md) — padrões de arquitetura (Saga, CQRS, Outbox)
- [ARCHITECTURE.md](./ARCHITECTURE.md) — camadas, MVC e microserviços

---

**Fonte:** adaptado do post "12 System Design Algorithms in Production" de Arslan Ahmad (DesignGurus.io).

---

## Apache Kafka (Problemas Reais)

Os 10 desafios mais comuns em sistemas orientados a eventos com Kafka e como resolvê-los.

### 1. Processamento de Mensagens Duplicadas
**Problema:** O consumidor recebe o mesmo evento duas vezes.
**Solução:** Torna o processamento **idempotente**. Usa um ID único no evento e verifica numa base de dados (ou Redis) se esse ID já foi processado antes de executares a ação.

### 2. Ordenação de Mensagens
**Problema:** Eventos de um pedido chegam fora de ordem.
**Solução:** O Kafka só garante ordem **dentro da mesma partição**. Define uma *Partition Key* (ex: o OrderId) para garantir que todas as mensagens desse pedido vão para a mesma partição.

### 3. Consumer Lag (Atraso)
**Problema:** Os produtores publicam mais rápido do que os consumidores conseguem processar.
**Solução:** Aumenta o número de partições no tópico e escala horizontalmente os consumidores. Otimiza o processamento (evita chamadas de rede lentas no loop).

### 4. Crash do Consumidor
**Problema:** O consumidor falha depois de processar a mensagem, mas antes de fazer commit do *offset*.
**Solução:** O Kafka vai reenviar a mensagem para outro consumidor do grupo. É por isso que o processamento tem de ser idempotente (ver ponto 1).

### 5. Poison Messages (Mensagens Venenosas)
**Problema:** Uma mensagem está corrompida ou tem um formato inválido e falha sempre, bloqueando o processamento do resto da fila.
**Solução:** Usa uma **Dead Letter Queue (DLQ)**. Após X tentativas falhadas, move a mensagem para um tópico separado (DLQ) e segue com a fila principal.

### 6. Estratégia de Retry
**Problema:** A API externa está em baixo momentaneamente.
**Solução:** Retry com **Exponential Backoff** (esperar 1s, 2s, 4s...). Se falhar persistentemente, envia para a DLQ.

### 7. Rebalanceamento de Partições
**Problema:** Um novo consumidor entra no grupo e as partições são redistribuídas, causando pausas.
**Solução:** Usa o CooperativeStickyAssignor (evita o "stop-the-world"). Garante que o teu consumidor tem um *Graceful Shutdown* para fazer commit dos offsets antes de sair.

### 8. Garantias de Entrega
**Problema:** Qual a diferença entre os modos de entrega?
**Solução:**
- **At-most-once:** Pode perder mensagens (rápido, sem retries).
- **At-least-once:** Pode duplicar mensagens (o padrão na maioria dos casos).
- **Exactly-once:** Garantido via transações no Kafka, mas **não** se aplica a sistemas externos (ex: chamar uma API de pagamento).

### 9. Kafka vs RabbitMQ
**Problema:** Qual escolher?
**Solução:**
- **Kafka:** Altíssimo throughput, retenção de mensagens (podes ler do passado), ideal para *Event Sourcing* e logs.
- **RabbitMQ:** Roteamento complexo, baixa latência, apaga a mensagem após o consumo. Ideal para *Task Queues*.

### 10. Evolução de Schema
**Problema:** O produtor altera a estrutura do evento, mas consumidores antigos ainda estão a correr.
**Solução:** Usa um **Schema Registry** (com Avro ou Protobuf). Define regras de compatibilidade (Backward/Forward) para garantir que a mudança não quebra os consumidores antigos.
