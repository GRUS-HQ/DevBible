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
