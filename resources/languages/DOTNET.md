# .NET Developer Growth Path

![Imagem](../images/dotnet-growth-path.jfif)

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


---

# Entity Framework Core (Performance)

Armadilhas comuns de performance no EF Core e como resolv
ê
-las.

## O Problema do N+1 e Execu
ç
ã
o Diferida (Deferred Execution)

O LINQ usa **execu
ç
ã
o diferida**. Isto significa que uma query como `var lista = context.Clientes.Where(x => x.Ativo);` **n
ã
o vai ao banco de dados** naquele momento. Ela s
ó
 
é
 executada quando voc
ê
 itera sobre os dados (ex: num `foreach`, ou ao chamar `.ToList()`).

### O Erro Cl
á
ssico
Se voc
ê
 fizer isto dentro de um loop, o EF Core vai enviar uma query para o banco **para cada itera
ç
ã
o**:

```csharp
// ❌ ERRADO: Isto dispara 4.000 queries no banco!
var clientes = context.Clientes;
foreach (var cliente in clientes)
{
    // O EF Core executa um SELECT para cada cliente aqui
    var encomendas = context.Encomendas.Where(e => e.ClienteId == cliente.Id).ToList(); 
}
```

### A Solu
ç
ã
o
Carregar os dados de uma vez usando `.Include()` (para navega
ç
ã
o) ou projetando os dados com `.Select()`.

```csharp
// ✅ CERTO: Uma 
ú
nica query ao banco
var clientesComEncomendas = context.Clientes
    .Include(c => c.Encomendas)
    .ToList();
```

### Regras de Ouro
- **Nunca** fa
ç
as queries dentro de um `foreach` ou `for`.
- Chama sempre `.ToList()` ou `.ToArray()` **antes** de iterar se precisares dos dados em mem
ó
ria.
- Usa `.AsNoTracking()` para queries de apenas leitura (leituras s
ã
o muito mais r
á
pidas).
- Inspeciona sempre o log do SQL gerado pelo EF Core no ambiente de desenvolvimento para ver quantas queries est
ã
o a ser disparadas.

---

## AI Agents & Microsoft .NET Skills

![Imagem](../images/dotnet_skills.jfif)

A Microsoft publicou um repositório open-source (dotnet/skills) com **99 skills** e 14 plugins para Agentes de IA (GitHub Copilot, Cursor, Claude Code, etc.).

Uma **skill** é uma pasta com instruções que o Agente de IA carrega apenas quando precisa. Escreves os passos uma vez e a IA segue-os sempre.

### Os 5 Plugins Essenciais
1. **dotnet-upgrade**: Migra projetos para versões mais recentes (.NET 8 para 10) e ativa *nullable reference types*.
2. **dotnet-data**: Contém a skill optimizing-ef-core-queries, que deteta queries N+1, escolhe o modo de tracking correto e remove armadilhas de performance no EF Core.
3. **dotnet-aspnet**: Ajuda a construir endpoints Web API e upload de ficheiros em Minimal APIs da forma correta.
4. **dotnet-test**: O maior plugin, com 22 skills para executar testes, filtrar e alternar entre frameworks de testes.
5. **dotnet-ai**: Para construir, depurar e testar servidores MCP (Model Context Protocol) com o SDK C#.

### Boas Práticas
- **Não instales as 99 skills**: Cada skill adiciona a sua descrição ao contexto do agente. Instala apenas os plugins que correspondem à tua stack.
- **Cria as tuas próprias skills**: As skills da Microsoft sabem .NET, mas não sabem as regras do *teu* projeto (ex: "não usamos repositórios", "as entidades têm X propriedades"). Cria skills customizadas para o teu estilo.
- **Sê explícito no prompt**: Em vez de deixar o agente adivinhar, diz qual skill queres usar (ex: "usa a skill de otimização de queries").
