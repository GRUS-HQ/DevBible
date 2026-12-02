# Bíblia Dev --- Guia de desenvolvimento de software

> Uma base de conhecimento prática para aprender, consultar e aplicar
> conceitos de desenvolvimento de software.
>
> **Foco principal:** C#, .NET e desenvolvimento backend.
>
> **Âmbito:** conceitos transversais que também se aplicam a outras
> linguagens, plataformas e áreas de engenharia de software.
>
> **Público-alvo:** estudantes, recém-licenciados, programadores
> juniores e developers que precisam de rever conceitos ou investigar
> problemas.
>
> **Objetivo:** explicar não só *o que* uma tecnologia faz, mas também
> *quando*, *porquê* e *como* a utilizar, quais os compromissos
> envolvidos e que erros evitar.

------------------------------------------------------------------------

## Índice

1.  [Como utilizar esta Bíblia Dev](#1-como-utilizar-esta-bíblia-dev)
2.  [Fundamentos de programação](#2-fundamentos-de-programação)
3.  [C# e .NET](#3-c-e-net)
4.  [Programação assíncrona e
    concorrência](#4-programação-assíncrona-e-concorrência)
5.  [Estruturas de dados e
    algoritmos](#5-estruturas-de-dados-e-algoritmos)
6.  [Programação orientada a objetos e princípios de
    design](#6-programação-orientada-a-objetos-e-princípios-de-design)
7.  [Arquitetura de software](#7-arquitetura-de-software)
8.  [Bases de dados e SQL](#8-bases-de-dados-e-sql)
9.  [Entity Framework Core](#9-entity-framework-core)
10. [Web, HTTP e APIs](#10-web-http-e-apis)
11. [ASP.NET Core](#11-aspnet-core)
12. [Segurança](#12-segurança)
13. [Testes e qualidade](#13-testes-e-qualidade)
14. [Git e GitHub](#14-git-e-github)
15. [Debugging e diagnóstico](#15-debugging-e-diagnóstico)
16. [Performance e memória](#16-performance-e-memória)
17. [Docker, CI/CD e cloud](#17-docker-cicd-e-cloud)
18. [Logging e observabilidade](#18-logging-e-observabilidade)
19. [Inteligência artificial no
    desenvolvimento](#19-inteligência-artificial-no-desenvolvimento)
20. [Trabalho profissional e
    colaboração](#20-trabalho-profissional-e-colaboração)
21. [Preparação para o primeiro
    emprego](#21-preparação-para-o-primeiro-emprego)
22. [Como investigar um problema](#22-como-investigar-um-problema)
23. [Como pedir ajuda a uma IA](#23-como-pedir-ajuda-a-uma-ia)
24. [Glossário](#24-glossário)
25. [Plano de aprendizagem sugerido](#25-plano-de-aprendizagem-sugerido)
26. [Fontes oficiais e documentação](#26-fontes-oficiais-e-documentação)

------------------------------------------------------------------------

# 1. Como utilizar esta Bíblia Dev

Este documento não pretende substituir documentação oficial, livros,
cursos ou experiência prática. É um ponto de partida e uma referência
para organizar conhecimento.

## 1.1. Princípios

-   **Compreender antes de memorizar:** perceber o problema que uma
    ferramenta resolve.
-   **Praticar:** experimentar os conceitos em pequenos programas e
    projetos.
-   **Consultar documentação:** aprender a encontrar informação na
    documentação oficial.
-   **Questionar abstrações:** compreender o que acontece por trás de
    frameworks e bibliotecas.
-   **Conhecer alternativas:** raramente existe uma única solução
    correta.
-   **Explicitar compromissos:** uma solução pode melhorar simplicidade
    e prejudicar performance, ou vice-versa.
-   **Não confundir familiaridade com domínio:** conseguir copiar um
    exemplo não significa conseguir adaptar ou diagnosticar a solução.
-   **Manter o conhecimento atualizado:** versões, APIs, recomendações e
    práticas mudam.

## 1.2. Como interpretar as recomendações

As recomendações deste documento devem ser lidas tendo em conta o
contexto:

-   **Regra geral:** orientação adequada à maioria dos projetos.
-   **Depende:** a escolha varia com os requisitos, escala, equipa ou
    ambiente.
-   **Evitar:** prática que costuma criar problemas, salvo justificação
    concreta.

Não aplicar padrões, arquiteturas ou tecnologias apenas porque aparecem
neste documento.

## 1.3. Níveis de conhecimento

| Nível | Significado |
| --- | --- |
| Reconhecer | Saber identificar o conceito e explicar para que serve. |
| Compreender | Explicar como funciona e quais as suas limitações. |
| Aplicar | Utilizá-lo sem depender de um tutorial passo a passo. |
| Diagnosticar | Investigar problemas e perceber comportamentos inesperados. |
| Avaliar | Comparar alternativas e justificar uma decisão técnica. |

Um programador júnior não precisa de dominar todos os tópicos. Deve
construir bases sólidas, saber pesquisar e conseguir explicar o
raciocínio por trás do seu trabalho.

------------------------------------------------------------------------

# 2. Fundamentos de programação

## 2.1. Variáveis e tipos

Uma variável representa um valor associado a um nome. O tipo determina
que valores pode representar e que operações são válidas.

Conceitos a conhecer:

-   Tipos primitivos e tipos compostos.
-   Tipos por valor e tipos por referência.
-   Conversões implícitas e explícitas.
-   Casting e parsing.
-   Inferência de tipos.
-   Constantes e valores imutáveis.
-   Âmbito (*scope*) e tempo de vida.

Em C#:

``` csharp
int age = 25;
decimal price = 19.99m;
string name = "Alex";
bool isActive = true;

var total = 10 + 20;
const int MaxRetries = 3;
```

`var` não significa que a variável seja dinâmica. O compilador determina
o tipo no momento da compilação.

## 2.2. Condições e ciclos

É necessário dominar:

-   `if`, `else` e `switch`.
-   `for`, `foreach`, `while` e `do while`.
-   `break` e `continue`.
-   Operadores lógicos e relacionais.
-   Operador ternário.
-   Pattern matching.

Evitar ciclos desnecessariamente complexos e condições profundamente
aninhadas. Extrair métodos com nomes claros pode melhorar a
legibilidade.

## 2.3. Métodos e funções

Um método encapsula uma operação.

Conhecer:

-   Parâmetros e valores de retorno.
-   Parâmetros opcionais e nomeados.
-   Sobrecarga (*overloading*).
-   Recursividade.
-   Métodos estáticos e de instância.
-   Expressões lambda.
-   Funções puras e efeitos secundários.

Um bom método deve ter uma responsabilidade clara e um nome que explique
a sua intenção.

## 2.4. Tratamento de erros

Em C#, as exceções representam situações em que uma operação não pode
prosseguir normalmente.

``` csharp
try
{
    var content = File.ReadAllText("config.json");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"Configuration file not found: {ex.Message}");
}
```

Boas práticas:

-   Capturar exceções quando existe uma ação útil a tomar.
-   Não utilizar `catch` vazio.
-   Não utilizar exceções como substituto de condições normais de
    controlo.
-   Preservar a exceção original quando se volta a lançar (`throw;`).
-   Não expor detalhes internos ou dados sensíveis ao utilizador.
-   Registar contexto suficiente para diagnosticar o problema.

## 2.5. Imutabilidade

Um objeto imutável não pode ter o seu estado alterado depois de criado.

A imutabilidade pode reduzir efeitos secundários e facilitar o
raciocínio sobre o programa.

Em C# existem, entre outras opções:

-   `readonly` fields.
-   `init` properties.
-   `record` e `record struct`.
-   Coleções imutáveis, quando apropriado.

Imutabilidade não significa que todos os objetos devam ser imutáveis. É
uma ferramenta de design.

------------------------------------------------------------------------

# 3. C# e .NET

## 3.1. O que é C#?

C# é uma linguagem de programação. É utilizada para escrever código que
pode ser executado em ambientes compatíveis, incluindo o .NET.

## 3.2. O que é .NET?

.NET é uma plataforma de desenvolvimento que inclui:

-   Runtime.
-   Bibliotecas base.
-   SDK e ferramentas de linha de comandos.
-   Compiladores.
-   Ferramentas de publicação e diagnóstico.

Não confundir:

| Termo | Significado |
| --- | --- |
| C# | Linguagem de programação. |
| .NET | Plataforma de desenvolvimento e execução. |
| .NET SDK | Ferramentas para desenvolver, compilar e publicar. |
| .NET Runtime | Ambiente necessário para executar aplicações dependentes do runtime. |
| CLR | Common Language Runtime, componente central de execução do .NET. |
| NuGet | Ecossistema e gestor de pacotes .NET. |
| MSBuild | Sistema de build utilizado por projetos .NET. |

## 3.3. Conceitos de C# a dominar

### Classes e objetos

Uma classe define estado e comportamento. Um objeto é uma instância de
uma classe.

``` csharp
public class Driver
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Driver(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

### Interfaces

Uma interface define um contrato que os tipos podem implementar.

``` csharp
public interface INotificationService
{
    Task SendAsync(string message);
}
```

As interfaces permitem separar contratos de implementações e facilitar
substituição de dependências e testes.

### Generics

Permitem escrever código reutilizável e seguro em termos de tipos.

``` csharp
public class Repository<T>
{
    private readonly List<T> _items = [];

    public void Add(T item) => _items.Add(item);
}
```

Conhecer constraints, tipos genéricos, métodos genéricos e os benefícios
de segurança de tipos.

### Delegates e eventos

-   **Delegate:** representa uma referência a um método com uma
    assinatura específica.
-   **Event:** mecanismo baseado em delegates para notificar
    subscritores de que algo aconteceu.
-   **Lambda:** forma concisa de escrever uma função anónima.

### Properties e encapsulamento

As properties permitem expor acesso controlado ao estado de um objeto.

``` csharp
public class Account
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount));

        Balance += amount;
    }
}
```

O estado interno deve ser protegido contra alterações inválidas.

## 3.4. Nullable Reference Types

Nullable Reference Types permitem ao compilador identificar potenciais
utilizações de valores nulos.

``` csharp
string name = "Alex";
string? nickname = null;
```

Conhecer:

-   `string` versus `string?`.
-   Operador `?.`.
-   Operador `??`.
-   Operador `??=`.
-   Null-forgiving operator `!` e os seus riscos.
-   Verificações de null e contratos de métodos.

Ativar nullable reference types em projetos novos e resolver os avisos
de forma consciente. Não eliminar avisos indiscriminadamente.

## 3.5. Collections

Coleções frequentes:

| Tipo | Utilização típica |
| --- | --- |
| `List<T>` | Lista dinâmica e ordenada. |
| `Dictionary<TKey,TValue>` | Pesquisa por chave. |
| `HashSet<T>` | Elementos únicos e operações de conjunto. |
| `Queue<T>` | FIFO: primeiro a entrar, primeiro a sair. |
| `Stack<T>` | LIFO: último a entrar, primeiro a sair. |
| `LinkedList<T>` | Lista duplamente ligada, em cenários específicos. |
| Arrays | Coleção de tamanho fixo. |

Escolher a coleção com base nas operações necessárias, não apenas por
hábito.

## 3.6. LINQ

LINQ permite consultar e transformar dados através de uma sintaxe
integrada na linguagem.

``` csharp
var activeUsers = users
    .Where(user => user.IsActive)
    .OrderBy(user => user.Name)
    .Select(user => user.Name)
    .ToList();
```

Conhecer:

-   `Where`, `Select`, `SelectMany`.
-   `OrderBy`, `ThenBy`.
-   `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`.
-   `Any`, `All`, `Contains`.
-   `GroupBy`, `Join`.
-   `Distinct`, `Skip`, `Take`.
-   Execução diferida (*deferred execution*).
-   Execução imediata e materialização.

Atenção: LINQ sobre coleções em memória e LINQ traduzido por um
provider, como EF Core, não têm necessariamente o mesmo comportamento ou
custo.

## 3.7. Recursos modernos de C#

Conhecer progressivamente:

-   Records.
-   Pattern matching.
-   Switch expressions.
-   Tuples.
-   `using` e `IDisposable`.
-   `await using` e `IAsyncDisposable`.
-   Collection expressions.
-   Primary constructors, quando adequados.
-   `Span<T>` e `Memory<T>` em cenários que justifiquem otimização.

Não utilizar funcionalidades recentes apenas por serem recentes. A
legibilidade e a compatibilidade também contam.

------------------------------------------------------------------------

# 4. Programação assíncrona e concorrência

## 4.1. Síncrono vs. assíncrono

Uma operação síncrona mantém o fluxo à espera de terminar. Uma operação
assíncrona permite aguardar uma operação sem bloquear desnecessariamente
a thread que a iniciou.

É particularmente útil em operações de I/O:

-   Pedidos HTTP.
-   Acesso a bases de dados.
-   Leitura e escrita de ficheiros.
-   Comunicação com serviços externos.

## 4.2. Task e async/await

``` csharp
public async Task<string> GetDataAsync(HttpClient client)
{
    return await client.GetStringAsync("https://example.com");
}
```

Conhecer:

-   `Task` e `Task<T>`.
-   `async` e `await`.
-   `CancellationToken`.
-   Propagação de exceções em tarefas.
-   `Task.WhenAll` e `Task.WhenAny`.
-   Diferença entre operações CPU-bound e I/O-bound.

## 4.3. Erros frequentes

-   Utilizar `.Result` ou `.Wait()` sem compreender o bloqueio.
-   Criar tarefas e não as aguardar (*fire-and-forget*) sem gestão de
    erros e ciclo de vida.
-   Utilizar `Task.Run` para todas as operações assíncronas.
-   Ignorar `CancellationToken`.
-   Partilhar estado mutável entre operações concorrentes sem
    sincronização.
-   Criar operações paralelas quando existe uma dependência sequencial.

## 4.4. Concorrência vs. paralelismo

-   **Concorrência:** várias operações progridem em períodos
    sobrepostos.
-   **Paralelismo:** várias operações executam efetivamente ao mesmo
    tempo, normalmente em diferentes núcleos.

Conhecer:

-   `lock`.
-   `SemaphoreSlim`.
-   `Interlocked`.
-   `ConcurrentDictionary`.
-   Race conditions.
-   Deadlocks.
-   Thread safety.
-   `Parallel.ForEachAsync`, quando adequado.

------------------------------------------------------------------------

# 5. Estruturas de dados e algoritmos

Não é necessário resolver problemas complexos de algoritmos diariamente
para ser um bom programador, mas é importante compreender os custos das
operações.

## 5.1. Big O

Big O descreve como o custo de um algoritmo cresce à medida que aumenta
o tamanho da entrada.

| Complexidade | Exemplo típico |
| --- | --- |
| O(1) | Acesso a um elemento de array por índice. |
| O(log n) | Pesquisa binária numa coleção ordenada. |
| O(n) | Percorrer uma lista. |
| O(n log n) | Algoritmos de ordenação eficientes comuns. |
| O(n²) | Comparar todos os pares numa coleção. |

A complexidade não descreve, por si só, o tempo real de execução.
Constantes, memória, cache e características dos dados também importam.

## 5.2. Estruturas fundamentais

Estudar:

-   Arrays.
-   Listas ligadas.
-   Pilhas e filas.
-   Hash tables.
-   Árvores.
-   Árvores binárias de pesquisa.
-   Heaps.
-   Grafos.

## 5.3. Algoritmos fundamentais

-   Pesquisa linear e binária.
-   Ordenação.
-   Recursividade.
-   Percursos de árvores e grafos.
-   BFS e DFS.
-   Hashing.
-   Estratégias de divisão e conquista.

Prioridade: perceber quando cada estrutura ou algoritmo é adequado e
qual o custo das operações.

------------------------------------------------------------------------

# 6. Programação orientada a objetos e princípios de design

## 6.1. Os pilares da OOP

-   **Encapsulamento:** proteger o estado e expor operações controladas.
-   **Abstração:** expor o essencial e esconder detalhes de
    implementação.
-   **Herança:** reutilizar ou especializar comportamento através de uma
    relação hierárquica.
-   **Polimorfismo:** tratar implementações diferentes através de um
    contrato comum.

Herança não deve ser utilizada apenas para evitar duplicação. Composição
é frequentemente uma alternativa mais flexível.

## 6.2. SOLID

| Princípio | Ideia |
| --- | --- |
| SRP | Uma classe deve ter uma responsabilidade bem definida e uma razão principal para mudar. |
| OCP | O sistema deve permitir extensão sem exigir alterações constantes ao código existente. |
| LSP | Uma implementação derivada deve respeitar as expectativas do contrato base. |
| ISP | Preferir interfaces pequenas e específicas a contratos demasiado abrangentes. |
| DIP | Módulos de alto nível devem depender de abstrações, não de implementações concretas. |

SOLID são princípios orientadores, não regras mecânicas. Aplicá-los sem
necessidade pode introduzir abstrações e complexidade desnecessárias.

## 6.3. Outros princípios úteis

-   DRY: evitar duplicação de conhecimento.
-   KISS: preferir soluções simples.
-   YAGNI: não implementar antecipadamente funcionalidades sem
    necessidade concreta.
-   Separation of Concerns: separar responsabilidades.
-   Composition over Inheritance: privilegiar composição quando torna o
    design mais flexível.
-   Fail Fast: detetar condições inválidas o mais cedo possível.

## 6.4. Design Patterns

Conhecer a intenção e os compromissos dos padrões mais comuns:

-   Factory.
-   Strategy.
-   Observer.
-   Decorator.
-   Adapter.
-   Facade.
-   Repository.
-   Unit of Work.
-   Builder.
-   Dependency Injection.

Um padrão não é um objetivo. Só deve ser aplicado quando resolve um
problema real de design.

------------------------------------------------------------------------

# 7. Arquitetura de software

## 7.1. Separação de responsabilidades

Uma aplicação deve separar responsabilidades de forma coerente. Por
exemplo:

-   Apresentação: interação com o utilizador ou exposição de endpoints.
-   Aplicação: coordenação de casos de uso.
-   Domínio: regras e conceitos centrais do negócio.
-   Infraestrutura: acesso a bases de dados, ficheiros, serviços
    externos e outros detalhes técnicos.

Esta divisão pode ser implementada de várias formas. Não é obrigatório
criar quatro projetos para todas as aplicações.

## 7.2. Camadas e dependências

Uma arquitetura em camadas procura limitar o conhecimento que cada
camada tem das restantes.

Uma regra frequente em arquiteturas orientadas ao domínio é fazer com
que as regras centrais não dependam diretamente de detalhes de
infraestrutura.

É necessário perceber:

-   Direção das dependências.
-   Contratos e interfaces.
-   Inversão de dependências.
-   Fronteiras entre módulos.
-   Responsabilidade de cada componente.

## 7.3. Dependency Injection

Dependency Injection (DI) permite fornecer a um componente as
dependências de que necessita, em vez de as construir diretamente.

No .NET, o contentor de DI inclui três lifetimes comuns:

| Lifetime | Comportamento |
| --- | --- |
| Transient | Nova instância sempre que é pedida. |
| Scoped | Uma instância por scope, normalmente por pedido HTTP numa aplicação web. |
| Singleton | Uma instância durante a vida do contentor. |

Atenção:

-   Um Singleton não deve depender diretamente de um serviço Scoped.
-   Serviços Singleton devem ser seguros para utilização concorrente, se
    forem partilhados entre operações.
-   Não registar tudo como Singleton por conveniência.
-   Compreender o ciclo de vida dos objetos e recursos.

## 7.4. Monólito vs. microservices

Um monólito é uma aplicação organizada e publicada como uma unidade.
Pode ter módulos internos bem separados.

Microservices são serviços autónomos, normalmente com publicação e
operação independentes e comunicação através de contratos.

Microservices acrescentam complexidade:

-   Comunicação de rede.
-   Falhas parciais.
-   Consistência distribuída.
-   Observabilidade.
-   Versionamento de contratos.
-   Deployment e operação.

Começar com um monólito modular é frequentemente uma escolha sensata.
Não dividir uma aplicação em microservices sem uma necessidade concreta.

## 7.5. CQRS

Command Query Responsibility Segregation separa operações que alteram
estado (*commands*) de operações que consultam estado (*queries*).

Não é obrigatório em todas as aplicações. Pode acrescentar complexidade
e deve ser utilizado quando a separação traz benefícios claros.

------------------------------------------------------------------------

# 8. Bases de dados e SQL

## 8.1. Conceitos relacionais

Conhecer:

-   Tabelas, linhas e colunas.
-   Chaves primárias.
-   Chaves estrangeiras.
-   Constraints.
-   Relações 1:1, 1:N e N:N.
-   Normalização.
-   Integridade referencial.
-   Tipos de dados.

## 8.2. SQL fundamental

É importante conseguir escrever SQL sem depender exclusivamente de um
ORM.

``` sql
SELECT
    d.Name,
    t.Name AS TeamName
FROM Driver AS d
INNER JOIN Team AS t
    ON t.Id = d.TeamId
WHERE d.IsActive = 1
ORDER BY d.Name;
```

Estudar:

-   `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
-   `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`.
-   `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`.
-   Subqueries.
-   CTEs.
-   Funções de agregação.
-   `NULL` e `IS NULL`.
-   `UNION` e `UNION ALL`.

## 8.3. Índices

Um índice pode acelerar pesquisas e ordenações, mas ocupa espaço e
acrescenta trabalho às operações de escrita.

Conhecer:

-   Índices simples e compostos.
-   Seletividade.
-   Índices únicos.
-   Índices clusterizados e não clusterizados, conforme o motor.
-   Planos de execução.

Não criar índices indiscriminadamente. Analisar as consultas e o plano
de execução.

## 8.4. Transações

Uma transação agrupa operações que devem respeitar uma unidade de
consistência.

ACID:

-   Atomicity.
-   Consistency.
-   Isolation.
-   Durability.

Conhecer níveis de isolamento, locks, deadlocks e concorrência de
escrita.

## 8.5. SQL injection

Nunca concatenar diretamente valores fornecidos pelo utilizador numa
instrução SQL.

Utilizar parâmetros:

``` csharp
using var command = connection.CreateCommand();
command.CommandText = "SELECT * FROM Users WHERE Id = $id";
command.Parameters.AddWithValue("$id", userId);
```

Os parâmetros protegem valores. Nomes de tabelas, colunas e direções de
ordenação dinâmicas exigem validação por whitelist, pois não podem
normalmente ser tratados como parâmetros de valor.

------------------------------------------------------------------------

# 9. Entity Framework Core

## 9.1. O que é EF Core?

Entity Framework Core é um ORM (*Object-Relational Mapper*) que permite
trabalhar com bases de dados relacionais através de objetos .NET.

Não elimina a necessidade de conhecer SQL.

## 9.2. Conceitos principais

-   `DbContext`.
-   `DbSet<T>`.
-   Entidades.
-   Configuração do modelo.
-   Fluent API.
-   Data Annotations.
-   Migrations.
-   Tracking e No Tracking.
-   Relationships.
-   Eager, explicit e lazy loading.
-   Transações.
-   Concurrency tokens.

## 9.3. Exemplo

``` csharp
public class AppDbContext : DbContext
{
    public DbSet<User> Users => Set<User>();

    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }
}
```

Consulta:

``` csharp
var users = await dbContext.Users
    .AsNoTracking()
    .Where(user => user.IsActive)
    .OrderBy(user => user.Name)
    .ToListAsync(cancellationToken);
```

## 9.4. Problemas frequentes

### N+1 queries

Ocorre quando uma consulta inicial é seguida de muitas consultas
adicionais, frequentemente ao aceder a relações de entidades.

Investigar o SQL gerado e escolher uma estratégia de carregamento
adequada.

### Tracking desnecessário

Para consultas apenas de leitura, `AsNoTracking()` pode reduzir
overhead.

### Materialização prematura

Chamar `ToList()` demasiado cedo pode transferir mais dados do que o
necessário e impedir que filtros seguintes sejam executados na base de
dados.

### Consultas ineficientes

Projetar apenas as colunas necessárias, paginar resultados e analisar o
SQL gerado.

## 9.5. Migrations

Migrations permitem evoluir o esquema da base de dados ao longo do
tempo.

Boas práticas:

-   Rever o código gerado.
-   Testar atualizações numa base de dados representativa.
-   Ter atenção a alterações destrutivas.
-   Não assumir que uma migration é automaticamente segura para
    produção.
-   Definir uma estratégia de backup e recuperação.

------------------------------------------------------------------------

# 10. Web, HTTP e APIs

## 10.1. Como funciona a Web

Um cliente envia um pedido HTTP a um servidor. O servidor processa o
pedido e devolve uma resposta.

Conhecer:

-   Client e server.
-   DNS.
-   TCP e TLS.
-   URLs.
-   Headers.
-   Cookies.
-   Query strings.
-   Request body e response body.
-   JSON.
-   CORS.

## 10.2. Métodos HTTP

| Método | Intenção habitual |
| --- | --- |
| GET | Obter um recurso. |
| POST | Submeter dados ou criar/processar um recurso. |
| PUT | Substituir a representação de um recurso. |
| PATCH | Alterar parcialmente um recurso. |
| DELETE | Remover um recurso. |

Conhecer também idempotência e segurança dos métodos HTTP. A semântica
exata deve ser respeitada no desenho da API.

## 10.3. Status codes

| Código | Significado |
| --- | --- |
| 200 | OK. |
| 201 | Created. |
| 202 | Accepted. |
| 204 | No Content. |
| 400 | Bad Request. |
| 401 | Unauthorized: falta autenticação válida. |
| 403 | Forbidden: o acesso não é permitido. |
| 404 | Not Found. |
| 409 | Conflict. |
| 422 | Unprocessable Content, quando adotado pela API. |
| 429 | Too Many Requests. |
| 500 | Internal Server Error. |
| 502 | Bad Gateway. |
| 503 | Service Unavailable. |

Não devolver sempre `200 OK`, mesmo quando ocorreu um erro.

## 10.4. REST

REST é um estilo arquitetural para sistemas distribuídos. Uma API REST
deve modelar recursos e respeitar a semântica HTTP.

Exemplo:

``` text
GET    /api/drivers
GET    /api/drivers/42
POST   /api/drivers
PUT    /api/drivers/42
PATCH  /api/drivers/42
DELETE /api/drivers/42
```

Boas práticas:

-   URLs consistentes.
-   Status codes adequados.
-   Validação de entrada.
-   Paginação em coleções grandes.
-   Versionamento quando necessário.
-   Contratos documentados.
-   Respostas de erro consistentes.
-   Autenticação e autorização apropriadas.

------------------------------------------------------------------------

# 11. ASP.NET Core

## 11.1. O que é?

ASP.NET Core é o framework .NET para construir aplicações web, APIs e
serviços HTTP.

## 11.2. Conceitos fundamentais

-   `Program.cs`.
-   Host e configuração.
-   Dependency Injection.
-   Middleware pipeline.
-   Routing.
-   Controllers.
-   Minimal APIs.
-   Model binding.
-   Validation.
-   Filters.
-   Configuration.
-   Logging.
-   Authentication e Authorization.
-   Health checks.
-   OpenAPI.

## 11.3. Middleware

Middleware são componentes executados no pipeline HTTP.

Podem:

-   Inspecionar pedidos.
-   Alterar respostas.
-   Executar lógica antes e depois do próximo middleware.
-   Terminar o pipeline.

A ordem é importante. Por exemplo, autenticação e autorização devem
estar posicionadas corretamente em relação ao routing e aos restantes
componentes.

## 11.4. Controllers vs. Minimal APIs

Ambos permitem construir APIs HTTP.

-   Controllers oferecem uma estrutura familiar, convenções e
    funcionalidades integradas.
-   Minimal APIs permitem definir endpoints com menos estrutura
    explícita.

A escolha depende da dimensão, organização, convenções e necessidades da
aplicação. Não existe uma regra universal segundo a qual uma opção seja
sempre superior.

## 11.5. Configuration e secrets

Utilizar configuração externa para valores que variam por ambiente.

Conhecer:

-   `appsettings.json`.
-   `appsettings.Development.json`.
-   Environment variables.
-   User Secrets em desenvolvimento.
-   Secret stores em produção.

Não colocar passwords, API keys ou connection strings sensíveis no
repositório.

------------------------------------------------------------------------

# 12. Segurança

Segurança não é uma funcionalidade para adicionar no fim. Deve fazer
parte do desenho e implementação da aplicação.

## 12.1. Authentication vs. Authorization

-   **Authentication:** determinar quem é o utilizador.
-   **Authorization:** determinar o que esse utilizador pode fazer.

## 12.2. Conceitos a conhecer

-   Password hashing.
-   Salts.
-   Sessions.
-   Cookies seguros.
-   JWT.
-   OAuth 2.0.
-   OpenID Connect.
-   Role-based authorization.
-   Claims-based authorization.
-   HTTPS e TLS.
-   CORS.
-   CSRF.
-   XSS.
-   SQL injection.
-   Rate limiting.
-   Gestão de secrets.

JWT não é, por si só, um sistema completo de autenticação. É um formato
de token. A sua utilização exige decisões corretas sobre emissão,
validação, expiração, armazenamento e revogação.

## 12.3. Práticas básicas

-   Validar todos os dados de entrada.
-   Aplicar autorização no servidor.
-   Não confiar em dados enviados pelo cliente.
-   Utilizar HTTPS.
-   Guardar passwords com algoritmos próprios para password hashing.
-   Não registar tokens ou passwords nos logs.
-   Manter dependências atualizadas.
-   Aplicar o princípio do menor privilégio.
-   Não expor stack traces em respostas públicas.
-   Rever vulnerabilidades das dependências.

------------------------------------------------------------------------

# 13. Testes e qualidade

## 13.1. Tipos de testes

| Tipo | Objetivo |
| --- | --- |
| Unit test | Testar uma unidade de comportamento isoladamente. |
| Integration test | Testar a interação entre componentes reais ou integrados. |
| End-to-end test | Testar um fluxo completo do ponto de vista do utilizador ou sistema externo. |
| Contract test | Verificar contratos entre serviços ou componentes. |
| Performance test | Medir comportamento sob determinada carga. |

## 13.2. AAA

Um padrão comum para organizar testes:

1.  Arrange: preparar dados e dependências.
2.  Act: executar a operação.
3.  Assert: verificar o resultado.

``` csharp
[Fact]
public void Add_ShouldReturnCorrectTotal()
{
    // Arrange
    var calculator = new Calculator();

    // Act
    var result = calculator.Add(2, 3);

    // Assert
    Assert.Equal(5, result);
}
```

## 13.3. O que testar?

Testar comportamento relevante:

-   Casos normais.
-   Limites.
-   Dados inválidos.
-   Valores nulos, quando aplicável.
-   Falhas externas.
-   Regras de negócio.
-   Permissões.
-   Concorrência, quando relevante.

Evitar testes que apenas repetem a implementação. Um teste deve proteger
o comportamento esperado.

## 13.4. Test doubles

-   Dummy.
-   Stub.
-   Fake.
-   Mock.

Não fazer mock de tudo. Em testes de integração, utilizar dependências
reais ou ambientes controlados quando isso produzir resultados mais
fiáveis.

## 13.5. Ferramentas .NET

Conhecer pelo menos uma framework:

-   xUnit.
-   NUnit.
-   MSTest.

Também conhecer `dotnet test`, cobertura de código e testes de
integração com `WebApplicationFactory`, quando aplicável.

------------------------------------------------------------------------

# 14. Git e GitHub

## 14.1. Conceitos

-   Repository.
-   Working tree.
-   Staging area.
-   Commit.
-   Branch.
-   Merge.
-   Rebase.
-   Remote.
-   Pull e push.
-   Pull request.
-   Merge conflict.
-   `.gitignore`.

## 14.2. Comandos essenciais

``` bash
git status
git add .
git commit -m "Add driver validation"
git log --oneline
git switch -c feature/driver-validation
git pull
git push
git diff
```

Compreender o efeito de cada comando antes de o executar, sobretudo em
operações que reescrevem histórico ou descartam alterações.

## 14.3. Commits

Um bom commit:

-   Representa uma alteração coerente.
-   Tem uma mensagem clara.
-   Evita misturar correções sem relação.
-   Não inclui ficheiros gerados ou secrets.
-   Permite perceber a intenção da alteração.

## 14.4. Pull requests

Uma pull request deve explicar:

-   O que mudou.
-   Por que razão mudou.
-   Como foi testado.
-   Se existem limitações ou riscos.
-   Se há alterações de configuração ou base de dados.

O código deve ser revisto por outras pessoas. Uma revisão não é apenas
procurar erros de sintaxe: é avaliar comportamento, legibilidade,
segurança e manutenção.

------------------------------------------------------------------------

# 15. Debugging e diagnóstico

Debugging é uma das competências mais importantes no trabalho real.

## 15.1. Processo de diagnóstico

1.  Reproduzir o problema.
2.  Identificar o comportamento esperado.
3.  Identificar o comportamento observado.
4.  Recolher mensagens de erro, logs e contexto.
5.  Formular uma hipótese.
6.  Testar a hipótese com a menor alteração possível.
7.  Corrigir a causa, não apenas o sintoma.
8.  Criar ou atualizar testes.
9.  Confirmar que não foram introduzidas regressões.

## 15.2. Ferramentas

-   Breakpoints.
-   Step Into, Step Over e Step Out.
-   Watch e Locals.
-   Call Stack.
-   Exception settings.
-   Debug e Release configurations.
-   Logs.
-   Profiler.
-   `dotnet-counters`.
-   `dotnet-trace`.
-   `dotnet-dump`.

## 15.3. Ler erros

Quando surge uma exceção:

-   Identificar o tipo.
-   Ler a mensagem completa.
-   Encontrar a primeira linha da aplicação na stack trace.
-   Perceber que argumentos e estado levaram ao erro.
-   Distinguir a origem da exceção dos locais onde foi propagada.

Não assumir que a última linha da stack trace é necessariamente a causa
do problema.

------------------------------------------------------------------------

# 16. Performance e memória

## 16.1. Princípio fundamental

Não otimizar com base em suposições. Medir, identificar o bottleneck e
só depois alterar o código.

## 16.2. Conceitos

-   CPU-bound vs. I/O-bound.
-   Latência e throughput.
-   Alocações de memória.
-   Garbage Collection.
-   LOH (Large Object Heap).
-   Boxing e unboxing.
-   Caching.
-   Batching.
-   Connection pooling.
-   Algoritmos e complexidade.

## 16.3. Garbage Collection

O .NET gere automaticamente grande parte da memória gerida.

Conhecer:

-   Stack e heap, sem simplificações excessivas.
-   Objetos geridos.
-   Referências e alcançabilidade.
-   Generational GC.
-   IDisposable e IAsyncDisposable.
-   Recursos não geridos.
-   `using` e `await using`.

O Garbage Collector não elimina a necessidade de libertar recursos como
ficheiros, sockets e ligações a bases de dados.

## 16.4. Performance de bases de dados

Muitas aplicações são limitadas pela base de dados ou pela rede, não
pelo código C#.

Investigar:

-   Número de consultas.
-   Índices.
-   Quantidade de dados transferidos.
-   Paginação.
-   N+1 queries.
-   Locks e contenção.
-   Planos de execução.

------------------------------------------------------------------------

# 17. Docker, CI/CD e cloud

## 17.1. Containers

Um container empacota uma aplicação e as dependências necessárias para a
executar num ambiente consistente.

Conhecer:

-   Imagens e containers.
-   Dockerfile.
-   Volumes.
-   Networks.
-   Environment variables.
-   Ports.
-   Docker Compose.
-   Multi-stage builds.

Containers não são máquinas virtuais completas. Partilham o kernel do
sistema operativo anfitrião, embora os detalhes variem por plataforma.

## 17.2. CI/CD

-   **Continuous Integration:** integrar alterações frequentemente e
    validar automaticamente através de builds e testes.
-   **Continuous Delivery:** manter o software num estado em que pode
    ser entregue.
-   **Continuous Deployment:** publicar automaticamente alterações que
    passam as verificações definidas.

Um pipeline básico pode executar:

1.  Restore.
2.  Build.
3.  Tests.
4.  Análise estática.
5.  Publicação de artefactos.

## 17.3. Cloud

Conhecer os conceitos independentemente do fornecedor:

-   Compute.
-   Storage.
-   Networking.
-   Managed databases.
-   Identity.
-   Secrets.
-   Monitoring.
-   Scaling.
-   Availability zones.
-   Backups.

Plataformas comuns: Azure, AWS e Google Cloud.

Para um programador .NET, Azure é uma plataforma natural a explorar, mas
não é obrigatório escolher Azure para aprender conceitos de cloud.

## 17.4. Deployment

Saber distinguir:

-   Desenvolvimento.
-   Testes.
-   Staging.
-   Produção.

Uma publicação deve considerar configuração, secrets, migrations,
backups, logs, health checks e plano de recuperação.

------------------------------------------------------------------------

# 18. Logging e observabilidade

## 18.1. Logging

Logs ajudam a perceber o que aconteceu numa aplicação.

No .NET, conhecer `ILogger<T>` e níveis:

-   Trace.
-   Debug.
-   Information.
-   Warning.
-   Error.
-   Critical.

Preferir logging estruturado:

``` csharp
logger.LogInformation(
    "Order {OrderId} was created for customer {CustomerId}",
    orderId,
    customerId);
```

Não registar passwords, tokens, dados pessoais desnecessários ou
informação confidencial.

## 18.2. Observabilidade

Os três pilares mais conhecidos:

-   **Logs:** acontecimentos e contexto.
-   **Metrics:** medições agregadas ao longo do tempo.
-   **Traces:** percurso de um pedido através de componentes e serviços.

OpenTelemetry é uma framework e ecossistema aberto para instrumentação e
recolha de telemetria.

É especialmente relevante em aplicações distribuídas, mas os conceitos
de diagnóstico são úteis em qualquer aplicação.

------------------------------------------------------------------------

# 19. Inteligência artificial no desenvolvimento

A IA pode acelerar aprendizagem, investigação e implementação. Não
substitui a responsabilidade técnica de quem entrega o código.

## 19.1. Utilizações úteis

-   Explicar código desconhecido.
-   Comparar abordagens.
-   Gerar exemplos mínimos.
-   Ajudar a interpretar erros.
-   Sugerir testes.
-   Rever código.
-   Criar documentação inicial.
-   Explorar APIs e bibliotecas.
-   Identificar hipóteses para investigar.

## 19.2. Riscos

-   Código plausível mas incorreto.
-   APIs inexistentes ou desatualizadas.
-   Vulnerabilidades.
-   Complexidade desnecessária.
-   Dependência sem compreensão.
-   Testes que apenas confirmam a implementação errada.
-   Exposição de código, credenciais ou dados confidenciais.

## 19.3. Regras de utilização

1.  Não aceitar código que não se consegue explicar.
2.  Confirmar APIs na documentação da versão utilizada.
3.  Compilar e executar o código.
4.  Criar ou executar testes.
5.  Rever segurança e tratamento de erros.
6.  Não enviar secrets ou dados confidenciais para ferramentas não
    autorizadas.
7.  Pedir à IA que explicite pressupostos e incertezas.
8.  Tratar sugestões como hipóteses, não como factos.

## 19.4. MCP e ferramentas

Model Context Protocol (MCP) é um protocolo para permitir que aplicações
de IA interajam com ferramentas e fontes de contexto.

É útil conhecer a sua finalidade, mas não é um pré-requisito para ser um
bom programador .NET.

------------------------------------------------------------------------

# 20. Trabalho profissional e colaboração

## 20.1. Ler código existente

Grande parte do trabalho de um developer consiste em compreender e
alterar código que já existe.

Praticar:

-   Seguir o fluxo de execução.
-   Identificar pontos de entrada.
-   Encontrar dependências.
-   Compreender contratos.
-   Localizar testes.
-   Identificar configuração.
-   Seguir uma operação da interface até à base de dados.
-   Perceber efeitos secundários.

## 20.2. Fazer alterações com segurança

Antes de alterar:

-   Compreender o problema.
-   Localizar a origem.
-   Verificar comportamentos existentes.
-   Identificar consumidores da funcionalidade.
-   Avaliar compatibilidade.

Depois de alterar:

-   Rever o diff.
-   Compilar.
-   Executar testes.
-   Testar manualmente quando necessário.
-   Atualizar documentação.
-   Confirmar que não foram introduzidas regressões.

## 20.3. Comunicação técnica

Uma boa comunicação descreve:

-   Contexto.
-   Problema.
-   Comportamento esperado.
-   Comportamento observado.
-   O que já foi investigado.
-   Evidências.
-   Próximo passo proposto.

Dizer "não funciona" é pouco útil. Explicar o erro, os passos para o
reproduzir e o resultado esperado permite que outra pessoa ajude.

## 20.4. Estimativas e incerteza

Não prometer estimativas sem compreender o trabalho.

Quando existe incerteza:

-   Dividir o trabalho em partes.
-   Identificar dependências.
-   Investigar primeiro o desconhecido.
-   Comunicar riscos.
-   Atualizar a estimativa quando surgem factos novos.

------------------------------------------------------------------------

# 21. Preparação para o primeiro emprego

## 21.1. O que se espera de um Junior Developer?

As expectativas variam entre empresas, mas um júnior deve procurar
demonstrar que consegue:

-   Escrever código legível.
-   Compreender conceitos fundamentais.
-   Aprender ferramentas e tecnologias.
-   Investigar erros.
-   Pedir ajuda com contexto.
-   Receber feedback.
-   Trabalhar com Git.
-   Criar e executar testes básicos.
-   Compreender código existente.
-   Reconhecer quando não sabe algo.
-   Explicar decisões e limitações.

Não é expectável que um recém-licenciado saiba desenhar sozinho sistemas
distribuídos de grande escala ou dominar todas as tecnologias de um
anúncio.

## 21.2. O que estudar primeiro para uma posição .NET júnior?

Prioridade elevada:

1.  C# e OOP.
2.  Collections, Generics e LINQ.
3.  Async/await e tratamento de erros.
4.  SQL e bases de dados relacionais.
5.  ASP.NET Core e APIs REST.
6.  Entity Framework Core ou acesso a dados com SQL.
7.  Git.
8.  Unit e integration testing.
9.  Debugging.
10. HTTP, autenticação e segurança básica.

Prioridade seguinte:

-   Docker.
-   CI/CD.
-   Cloud.
-   Logging e observabilidade.
-   Arquitetura e padrões de design mais avançados.

Tecnologias como Blazor, Native AOT, microservices, MCP e OpenTelemetry
devem ser exploradas de acordo com os projetos e vagas pretendidas, não
por obrigação.

## 21.3. Projetos de portefólio

Um projeto de portefólio deve demonstrar capacidade de resolver um
problema, não apenas acumular tecnologias.

Um bom projeto pode incluir:

-   Problema e objetivo bem definidos.
-   README claro.
-   Arquitetura explicada.
-   Código organizado.
-   Persistência de dados.
-   Validação.
-   Tratamento de erros.
-   Testes.
-   Instruções para executar.
-   Dados de demonstração, quando adequados.
-   Screenshots ou demonstração.
-   Limitações conhecidas e melhorias futuras.

É preferível ter dois projetos bem explicados e funcionais do que dez
repositórios incompletos.

## 21.4. Como explicar um projeto numa entrevista

Preparar respostas para:

-   Que problema resolve?
-   Que decisões arquiteturais tomaste?
-   Por que escolheste esta tecnologia?
-   Como modelaste os dados?
-   Como trataste erros?
-   Que testes criaste?
-   Qual foi o problema técnico mais difícil?
-   O que farias de forma diferente?
-   Que limitações conheces?

Não apresentar código gerado por IA como se fosse uma decisão que se
compreende quando não se consegue explicar o seu funcionamento.

## 21.5. Quando não se sabe responder

Uma resposta profissional pode ser:

> Não trabalhei diretamente com essa tecnologia. Conheço o conceito
> geral, mas não quero inventar uma resposta. Explicaria como
> investigaria o problema e que documentação ou ferramentas consultaria.

É melhor demonstrar honestidade e capacidade de raciocínio do que fingir
domínio.

------------------------------------------------------------------------

# 22. Como investigar um problema

Utilizar este processo como checklist.

## 22.1. Definir o problema

-   O que deveria acontecer?
-   O que aconteceu?
-   Em que condições?
-   É reproduzível?
-   Quando começou?
-   Afeta todos os utilizadores ou apenas alguns?

## 22.2. Recolher evidências

-   Mensagem de erro completa.
-   Stack trace.
-   Logs relevantes.
-   Versões de runtime e dependências.
-   Configuração relevante, sem secrets.
-   Passos para reproduzir.
-   Código mínimo que demonstra o problema.

## 22.3. Formular hipóteses

Criar hipóteses específicas e testáveis.

Exemplo:

-   Hipótese: a consulta devolve duplicados por causa de uma relação
    1:N.
-   Teste: inspecionar o SQL e os dados relacionados.
-   Resultado: confirmar ou rejeitar a hipótese.

Evitar alterar cinco coisas ao mesmo tempo. Isso dificulta perceber qual
alteração resolveu ou agravou o problema.

## 22.4. Validar a correção

-   Reproduzir o problema antes da correção.
-   Criar um teste que falhe antes da correção, quando possível.
-   Implementar a alteração.
-   Executar o teste.
-   Executar a suite relevante.
-   Rever efeitos secundários.
-   Documentar decisões não óbvias.

------------------------------------------------------------------------

# 23. Como pedir ajuda a uma IA

A qualidade da resposta depende muito do contexto fornecido.

## 23.1. Estrutura recomendada

``` text
Contexto:
Estou a desenvolver [tipo de aplicação] com [tecnologias e versões].

Objetivo:
Quero [resultado concreto].

Problema:
Atualmente acontece [comportamento observado].

Comportamento esperado:
Deveria acontecer [resultado esperado].

Código relevante:
[Excerto mínimo e completo para compreender o problema.]

Erro:
[Mensagem completa e stack trace, se existir.]

O que já tentei:
[Experiências realizadas e respetivos resultados.]

Restrições:
[Arquitetura, bibliotecas, compatibilidade, regras do projeto.]

Pedido:
1. Explica a causa provável.
2. Distingue factos de hipóteses.
3. Apresenta alternativas e respetivos compromissos.
4. Recomenda uma solução justificada.
5. Indica como testar a solução.
6. Não inventes APIs. Assinala o que precisa de confirmação na documentação.
```

## 23.2. Pedidos úteis

### Compreender um conceito

> Explica Dependency Injection em .NET. Começa pela motivação, mostra um
> exemplo simples e depois explica os lifetimes. Compara também com a
> criação manual de dependências.

### Rever código

> Revê este código quanto a correção, legibilidade, segurança,
> performance e manutenção. Identifica primeiro problemas concretos. Não
> proponhas abstrações sem justificação.

### Investigar um erro

> Analisa esta stack trace e o código relacionado. Identifica a primeira
> falha relevante, apresenta hipóteses ordenadas por probabilidade e
> indica como confirmar cada uma.

### Comparar tecnologias

> Compara EF Core e acesso direto a SQL para este cenário. Considera
> complexidade, performance, manutenção, testabilidade e controlo sobre
> as consultas. Não declares um vencedor universal.

### Aprender através de exercícios

> Cria um exercício progressivo sobre LINQ. Não reveles a solução
> imediatamente. Dá pistas graduais e avalia a minha solução.

## 23.3. Como avaliar uma resposta da IA

Perguntar:

-   A API existe na versão que utilizo?
-   O código compila?
-   A solução respeita a arquitetura existente?
-   Há riscos de segurança?
-   Há efeitos secundários?
-   A solução trata erros e cancelamento?
-   Existem testes?
-   A explicação corresponde ao código?
-   Há uma alternativa mais simples?

Uma resposta convincente não é necessariamente uma resposta correta.

------------------------------------------------------------------------

# 24. Glossário

| Termo | Explicação curta |
| --- | --- |
| API | Interface que permite a comunicação entre componentes ou sistemas. |
| ORM | Ferramenta que mapeia objetos para estruturas relacionais. |
| SDK | Conjunto de ferramentas para desenvolver para uma plataforma. |
| Runtime | Ambiente que executa uma aplicação. |
| Framework | Estrutura de software que fornece convenções e funcionalidades. |
| Library | Código reutilizável chamado pela aplicação. |
| Dependency | Componente de que outro componente necessita. |
| DI | Técnica para fornecer dependências a componentes. |
| DTO | Objeto utilizado para transportar dados entre fronteiras. |
| Entity | Objeto que representa uma entidade do domínio ou uma linha persistente, conforme o contexto. |
| Middleware | Componente de um pipeline de processamento HTTP. |
| Endpoint | Ponto de entrada de uma operação numa API. |
| Serialization | Conversão de objetos para um formato de representação. |
| Deserialization | Conversão de uma representação para objetos. |
| Migration | Alteração versionada do esquema da base de dados. |
| Transaction | Conjunto de operações tratado como uma unidade de consistência. |
| Mock | Objeto de teste que simula comportamento e permite verificar interações. |
| Refactoring | Alteração da estrutura interna sem mudar o comportamento observável. |
| Regression | Erro introduzido numa funcionalidade que anteriormente funcionava. |
| Technical debt | Custo futuro criado por decisões técnicas que tornam alterações mais difíceis. |
| CI/CD | Práticas de integração e entrega/publicação contínuas. |
| Observability | Capacidade de compreender o estado interno de um sistema através dos seus sinais. |
| Scalability | Capacidade de lidar com o crescimento da carga. |
| Idempotency | Propriedade segundo a qual repetir uma operação produz o mesmo efeito final. |
| Race condition | Resultado dependente da ordem ou temporização de operações concorrentes. |
| Deadlock | Situação em que operações ficam bloqueadas à espera umas das outras. |
| Latency | Tempo que uma operação demora a produzir resposta. |
| Throughput | Quantidade de trabalho processado por unidade de tempo. |

------------------------------------------------------------------------

# 25. Plano de aprendizagem sugerido

Este plano é uma sequência de referência, não um calendário obrigatório.
Ajustar ao conhecimento atual, às vagas pretendidas e ao tempo
disponível.

## Etapa 1 --- Fundamentos

-   [ ] C# básico e intermédio.
-   [ ] OOP e interfaces.
-   [ ] Collections e Generics.
-   [ ] LINQ.
-   [ ] Exceptions e Nullable Reference Types.
-   [ ] Async/await.
-   [ ] Git básico.
-   [ ] Debugging.

**Resultado esperado:** conseguir desenvolver uma aplicação pequena em
C#, organizar o código e investigar erros comuns.

## Etapa 2 --- Dados e persistência

-   [ ] SQL.
-   [ ] Modelação relacional.
-   [ ] Joins e agregações.
-   [ ] Índices e transações.
-   [ ] EF Core.
-   [ ] Migrations.
-   [ ] Tratamento de erros de persistência.

**Resultado esperado:** conseguir modelar dados, persistir informação e
explicar as consultas executadas.

## Etapa 3 --- Backend

-   [ ] HTTP.
-   [ ] REST.
-   [ ] ASP.NET Core.
-   [ ] Controllers ou Minimal APIs.
-   [ ] Dependency Injection.
-   [ ] Middleware.
-   [ ] Validação.
-   [ ] Authentication e Authorization.
-   [ ] OpenAPI.

**Resultado esperado:** desenvolver uma API funcional, documentada e com
persistência.

## Etapa 4 --- Qualidade profissional

-   [ ] Unit testing.
-   [ ] Integration testing.
-   [ ] Logging.
-   [ ] Segurança básica.
-   [ ] Configuração por ambiente.
-   [ ] Git branches e pull requests.
-   [ ] README e documentação.
-   [ ] Revisão de código.

**Resultado esperado:** conseguir demonstrar que a aplicação é testável,
compreensível e preparada para manutenção.

## Etapa 5 --- Entrega e especialização

-   [ ] Docker.
-   [ ] CI/CD.
-   [ ] Deployment.
-   [ ] Fundamentos de cloud.
-   [ ] Monitoring.
-   [ ] Performance.
-   [ ] Uma especialização alinhada com as vagas.

**Resultado esperado:** conseguir executar e entregar a aplicação num
ambiente diferente da máquina de desenvolvimento.

## Critério para avançar

Não é necessário dominar cada tópico. Avançar quando se consegue:

1.  Explicar o conceito com palavras próprias.
2.  Aplicá-lo num exemplo sem copiar integralmente um tutorial.
3.  Identificar erros comuns.
4.  Consultar documentação para resolver dúvidas.
5.  Justificar a escolha numa situação concreta.

------------------------------------------------------------------------

# 26. Fontes oficiais e documentação

A documentação oficial deve ser a referência principal para confirmar
APIs, versões, configurações e recomendações.

## .NET e C#

-   [.NET Documentation](https://learn.microsoft.com/dotnet/)
-   [C# Documentation](https://learn.microsoft.com/dotnet/csharp/)
-   [.NET API Browser](https://learn.microsoft.com/dotnet/api/)
-   [.NET What's
    New](https://learn.microsoft.com/dotnet/core/whats-new/)
-   [.NET Support
    Policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)

## ASP.NET Core e dados

-   [ASP.NET Core
    Documentation](https://learn.microsoft.com/aspnet/core/)
-   [Entity Framework Core
    Documentation](https://learn.microsoft.com/ef/core/)
-   [SQL Server Documentation](https://learn.microsoft.com/sql/)
-   [SQLite Documentation](https://www.sqlite.org/docs.html)

## Testes e ferramentas

-   [Microsoft Testing
    Documentation](https://learn.microsoft.com/dotnet/core/testing/)
-   [xUnit](https://xunit.net/)
-   [Git Documentation](https://git-scm.com/doc)
-   [GitHub Documentation](https://docs.github.com/)
-   [Docker Documentation](https://docs.docker.com/)

## Web e segurança

-   [MDN Web Docs](https://developer.mozilla.org/)
-   [HTTP Semantics --- RFC
    9110](https://www.rfc-editor.org/rfc/rfc9110)
-   [OWASP Top 10](https://owasp.org/www-project-top-ten/)
-   [OWASP Cheat Sheet
    Series](https://cheatsheetseries.owasp.org/cheatsheets/)

## Cloud e observabilidade

-   [Microsoft Azure Documentation](https://learn.microsoft.com/azure/)
-   [AWS Documentation](https://docs.aws.amazon.com/)
-   [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

------------------------------------------------------------------------

# Manutenção deste documento

Este documento deve evoluir com o ecossistema e com as necessidades dos
seus utilizadores.

Ao acrescentar conteúdo:

-   Explicar o conceito antes de apresentar ferramentas.
-   Incluir exemplos pequenos e executáveis.
-   Indicar a versão relevante quando a informação depender dela.
-   Distinguir comportamento garantido de recomendações.
-   Incluir limitações e erros frequentes.
-   Preferir documentação oficial como fonte.
-   Evitar duplicar conteúdo já explicado noutra secção.
-   Rever ligações e referências periodicamente.
-   Não apresentar uma preferência pessoal como regra universal.

**Última revisão:** 2 de dezembro de 2026

**Estado:** documento inicial; sujeito a revisão e expansão.
