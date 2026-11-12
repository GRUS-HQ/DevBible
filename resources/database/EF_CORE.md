# EF Core Performance (Armadilhas Comuns)

![Imagem](../images/ef_core_mistakes.jfif)

Erros que silenciosamente destroem a performance de uma aplicação.

## 1. Chamar `ToList()` Demasiado Cedo
**Problema:** Materializar a query antes de aplicar filtros (`Where`) ou ordenações (`OrderBy`).
**Solução:** Mantém a query como `IQueryable` o máximo de tempo possível, para que o SQL final seja gerado com todos os filtros aplicados no servidor.

## 2. Esquecer o `AsNoTracking()`
**Problema:** O EF Core guarda em memória o estado de todas as entidades lidas para detetar alterações. Em leituras, isto é um desperdício enorme de memória e CPU.
**Solução:** Para queries de apenas leitura (dashboards, relatórios), usa sempre `.AsNoTracking().ToList()`.

## 3. Selecionar Entidades Inteiras
**Problema:** Fazer `context.Teams.ToList()` quando só precisas do nome e do ID, traz colunas desnecessárias da base de dados.
**Solução:** Usa projeções com `.Select(t => new { t.Id, t.Name })`.

## 4. O Problema do N+1 Query
**Problema:** Fazer queries dentro de um `foreach`. O EF Core dispara uma query para cada iteração.
**Solução:** Usa `.Include()` para carregar relações de uma vez, ou projeta os dados para uma única query.

## 5. Faltam Índices na Base de Dados
**Problema:** O EF Core gera `WHERE` e `ORDER BY`, mas sem índices na base de dados, o SQL Server/PostgreSQL tem de varrer a tabela toda.
**Solução:** Adiciona índices às colunas que usas frequentemente nos filtros, configurando-os no `OnModelCreating` com `.HasIndex()`.

## 6. Usar `.Count() > 0` em vez de `.Any()`
**Problema:** O `.Count()` obriga a base de dados a contar *todos* os registos. Se só queres saber se existe pelo menos um, é um desperdício de recursos.
**Solução:** Usa `.Any()` (retorna `true` assim que encontra o primeiro).

## 7. Múltiplos `SaveChanges()` no mesmo fluxo
**Problema:** Fazer um `SaveChanges()` dentro de um loop para inserir 100 registos. Isso gera 100 transações na base de dados.
**Solução:** Adiciona as entidades ao `context` e chama `.SaveChanges()` **uma única vez** no fim do processo.

## 8. Falta de Paginação
**Problema:** Fazer `.ToList()` a uma tabela com 1 milhão de registos. A app fica sem memória e o utilizador espera uma eternidade.
**Solução:** Usa `.Skip(pageIndex * pageSize).Take(pageSize)` para paginar os resultados.

## 9. Ignorar Métodos Assíncronos
**Problema:** Usar `.ToList()` em vez de `.ToListAsync()`.
**Solução:** Usa sempre as versões assíncronas (`ToListAsync`, `FirstOrDefaultAsync`, etc.) para não bloquear as threads do servidor web.

## 10. Lógica Complexa Dentro das Queries
**Problema:** Escrever métodos C# personalizados dentro do `.Where()`. O EF Core não consegue traduzir isso para SQL e, por vezes, carrega a tabela toda para a memória antes de filtrar (Client Evaluation).
**Solução:** Garante que tudo o que está dentro da query pode ser traduzido para SQL. Se for demasiado complexo, faz o filtro na base de dados primeiro (com `.Where` simples) e processa o resto em memória (com `AsEnumerable()`).
