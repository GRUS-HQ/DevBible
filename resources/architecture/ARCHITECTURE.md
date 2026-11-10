# Arquitetura de Software

Existem vários tipos de arquiteturas de software, cada uma com os seus pontos fortes e contextos de aplicação. A escolha depende sempre das necessidades específicas do projeto, do tamanho da equipa e dos requisitos de escalabilidade.

---

## Índice

- [Arquitetura em Camadas](#arquitetura-em-camadas)
- [Arquitetura MVC (Model-View-Controller)](#arquitetura-mvc-model-view-controller)
- [Arquitetura de Microserviços](#arquitetura-de-microserviços)

---

## Arquitetura em Camadas

Esta arquitetura é uma escolha frequente em softwares de grande escala, pois permite que cada camada seja desenvolvida e mantida de forma independente.

Nesta organização, o código dispõe-se em camadas empilhadas. Na sua versão mais estrita, cada camada só comunica com a camada imediatamente abaixo. No entanto, na prática, muitos projetos adotam uma versão relaxada, onde a camada de apresentação pode chamar a camada de dados diretamente para operações de leitura, sem passar pela lógica de negócio. As camadas mais comuns são:

- **Camada de Apresentação (Presentation Layer)**: é onde se encontra a interface com o utilizador, páginas web, ecrãs de uma aplicação desktop ou mobile. A sua única responsabilidade consiste em mostrar dados e receber o input do utilizador. Não contém regras de negócio.
- **Camada de Lógica de Negócio (Business Logic Layer)**: também designada como camada de domínio. Aqui residem todas as regras do negócio, por exemplo, *"um utilizador só pode fazer um empréstimo se não tiver livros em atraso"*. É o coração da aplicação.
- **Camada de Acesso a Dados (Data Access Layer)**: responsável pela comunicação com a base de dados ou com APIs externas. Contém as `queries`, os comandos SQL ou as chamadas a serviços externos. A lógica de negócio não precisa de conhecer os detalhes sobre o armazenamento dos dados.
- **Camada de Infraestrutura (Cross-cutting)**: atravessa todas as anteriores e fornece funcionalidades transversais, como `logging`, autenticação, autorização e gestão de configurações.

Um exemplo prático: quando um utilizador clica em *"Confirmar Pedido"* na interface (Apresentação), essa ação chega ao `Controller`, que chama a camada de negócio para validar o stock e calcular o total. A camada de negócio, por sua vez, solicita à camada de acesso a dados que guarde o pedido na base de dados.

As principais vantagens são: a separação de responsabilidades (cada camada tem uma função específica), a facilidade em trocar tecnologias (por exemplo, mudar de SQL Server para PostgreSQL afeta apenas a camada de dados) e a simplificação dos testes (podemos testar a lógica de negócio sem recorrer a uma interface ou base de dados real).

---

## Arquitetura MVC (Model-View-Controller)

Esta arquitetura é muito utilizada em aplicações web que precisam de separar a lógica de negócio da interface do utilizador.

O `Model` trata dos dados e da lógica de negócio (embora, em muitas implementações atuais, o `Model` seja anémico e a lógica de negócio esteja em serviços separados), a `View` apresenta a informação ao utilizador, e o `Controller` recebe os `inputs` e coordena as respostas entre o `Model` e a `View`.

Esta arquitetura é adequada para projetos com interfaces dinâmicas, como websites com painéis de administração, e-commerces ou blogs.

A maior vantagem é que permite alterar a interface sem tocar na lógica de negócio, e vice-versa, o que facilita a manutenção e os testes. No entanto, é preciso ter atenção a um anti-padrão comum: o *"Fat Controller"* (Controller gordo), que ocorre quando colocamos demasiada lógica de negócio ou de validação no `Controller`, em vez de a delegar na camada de modelo ou de serviços.

---

## Arquitetura de Microserviços

Esta arquitetura é recomendada para sistemas grandes e complexos que necessitam de escalar de forma independente.

Em vez de uma aplicação única (monólito), cada funcionalidade constitui um serviço separado, e estes serviços comunicam entre si através de APIs.

Este modelo ajusta-se bem quando uma equipa grande trabalha no mesmo projeto, quando certas partes do sistema têm necessidades de recursos muito diferentes, ou quando é necessário fazer o `deploy` de funcionalidades específicas sem afetar o sistema no seu todo.

Cada microserviço pode ser escrito numa linguagem diferente e pode usar a base de dados que melhor se adapta ao seu propósito.

**Desvantagens a considerar:** esta arquitetura introduz uma complexidade acrescida. É necessário gerir a latência da rede, lidar com a consistência eventual dos dados, orquestrar transações distribuídas e suportar custos mais elevados de infraestrutura e de `DevOps`. Não é uma solução adequada para projetos pequenos ou para equipas sem experiência em sistemas distribuídos.

---

# Architecture Patterns

Padrões de arquitetura organizados por nível de experiência. Complementa [ARCHITECTURE.md](./ARCHITECTURE.md), [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_SYSTEMS.md) e [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md).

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
- [DISTRIBUTED_PATTERNS.md](./DISTRIBUTED_SYSTEMS.md) — 12 padrões de sistemas distribuídos
- [SYSTEM_DESIGN.md](./SYSTEM_DESIGN.md) — fundamentos de escalabilidade
