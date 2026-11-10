# SQLite

Padrões e boas práticas ao usar SQLite, sobretudo em apps .NET (WPF/CLI).

## Índice

- [Gestão de ficheiros](#gestão-de-ficheiros)
- [Schema e migração](#schema-e-migração)
- [Queries](#queries)
- [Saves e isolamento](#saves-e-isolamento)
- [Connection pooling](#connection-pooling)
- [Transações](#transações)
- [Encoding no Windows](#encoding-no-windows)
- [Licenciamento de dados seed](#licenciamento-de-dados-seed)

## Gestão de ficheiros

- Adiciona ao `.gitignore`:
  - `*.db`, `*.sqlite`, `*.sqlite3` (bases de execução)
  - `*.db-wal`, `*.db-shm` (auxiliares do SQLite)
  - `bin/`, `obj/`, `.vs/`, `TestResults/`, `*.user`
- A base de dados **nunca** deve ser versionada — só o *template* de schema (DDL + seed).
- O template é um ficheiro de schema, **não** uma base com dados reais nem caminhos absolutos da tua máquina.

## Schema e migração

- Qualquer alteração de colunas/tabelas exige:
  - **Deteção de versão** do save (ex: tabela `schema_version`).
  - **Migração explícita** ou passo documentado de recriação.
- Sem isto, bases antigas falham ou leem valores `NULL` silenciosamente.
- Adiciona **testes de migração** — migrar de cada versão anterior para a atual.
- Documenta no `README` como regenerar o template.

## Queries

- **Sempre parametrizadas** — mesmo em SQLite local. O hábito protege-te se o modelo evoluir para multi-utilizador.
- Não construas `WHERE`/`ORDER BY` por concatenação.
- Prefere `LEFT JOIN` + validação explícita a `INNER JOIN` — o `INNER JOIN` esconde dados incompletos.
- Valida os **limites dos atributos** no modelo ou no repositório (evita `NaN`, `Infinity`, negativos).

## Saves e isolamento

- Cada save no seu próprio ficheiro/pasta — **sem escrita partilhada** entre saves.
- Abrir um save não deve afetar nem corromper os outros.
- **Nomes de save** são input do utilizador → sanitiza antes de usar como nome de ficheiro:
  - Sem `..`, sem separadores de caminho, sem `<>:"/\|?*`.
  - Resolve o caminho a partir do diretório de saves, nunca do input cru.
- Ao apagar um save:
  - Remove também os auxiliares (`*.db-wal`, `*.db-shm`, logs, thumbnails).
  - Trata o caso de o ficheiro estar em uso por outro processo.
  - Confirmação deve mostrar o **nome** do save, não "este save".
- Eliminação em lote: mostra o número/lista de saves a eliminar e reporta falhas individuais sem interromper o lote a meio.

## Connection pooling

- Desativar o pooling resolve visibilidade de dados, mas:
  - Aumenta pressão de I/O (cada operação abre/fecha ligação).
  - Exige `using`/`Dispose` em **todas** as ligações — senão acumulam-se file handles e o ficheiro fica bloqueado.

## Transações

- Operações multi-passo (ex: reset de standings ao iniciar época, atribuição de fornecedores) devem correr numa **transação explícita**.
- Um reset não deve apagar histórico — arquiva ou marca como inativo.
- Se falhar a meio, não podes ficar com estado parcial.

## Encoding no Windows

- Ficheiros `.cs`, `.sql`, `.xaml` em **UTF-8** (com ou sem BOM, conforme convenção) — ANSI/Windows-1252 corrompe acentos.
- No arranque do CLI: `Console.OutputEncoding = Encoding.UTF8;` — caso contrário acentos saem errados na consola.
- Verificação rápida: `EF BB BF` no início = UTF-8 **com** BOM; começar directamente com o primeiro caractere = UTF-8 **sem** BOM. Ambos são UTF-8 válido.
- Nunca traduzas palavras-chave SQL, nomes de colunas ou identificadores.

## Licenciamento de dados seed

- Se o seed usar **nomes reais** (equipas, pilotos, circuitos, patrocinadores), confirma que tens direitos para os versionar num repositório público.
- A solução mais segura é usar **nomes fictícios** (ex: "Circuito da Costa" em vez de "Silverstone").
- Cores aproximadas de equipas reais + nomes reais pode ser sensível; nomes fictícios resolvem.
