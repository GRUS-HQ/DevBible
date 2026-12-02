# EF Core Performance (Common Pitfalls)

![Image](../../images/ef_core_mistakes.jfif)

Mistakes that silently destroy an application's performance.

## 1. Calling `ToList()` Too Early
**Problem:** Materializing the query before applying filters (`Where`) or ordering (`OrderBy`).
**Solution:** Keep the query as `IQueryable` for as long as possible, so the final SQL is generated with all filters applied on the server.

## 2. Forgetting `AsNoTracking()`
**Problem:** EF Core keeps in memory the state of every entity it reads to detect changes. On reads, this is a huge waste of memory and CPU.
**Solution:** For read-only queries (dashboards, reports), always use `.AsNoTracking().ToList()`.

## 3. Selecting Whole Entities
**Problem:** Doing `context.Teams.ToList()` when you only need the name and ID brings unnecessary columns from the database.
**Solution:** Use projections with `.Select(t => new { t.Id, t.Name })`.

## 4. The N+1 Query Problem
**Problem:** Running queries inside a `foreach`. EF Core fires one query for each iteration.
**Solution:** Use `.Include()` to load relations at once, or project the data into a single query.

## 5. Missing Indexes in the Database
**Problem:** EF Core generates `WHERE` and `ORDER BY`, but without indexes in the database, SQL Server/PostgreSQL has to scan the whole table.
**Solution:** Add indexes to the columns you frequently use in filters, configuring them in `OnModelCreating` with `.HasIndex()`.

## 6. Using `.Count() > 0` Instead of `.Any()`
**Problem:** `.Count()` forces the database to count *all* records. If you only want to know whether at least one exists, it is a waste of resources.
**Solution:** Use `.Any()` (returns `true` as soon as it finds the first).

## 7. Multiple `SaveChanges()` in the Same Flow
**Problem:** Calling `SaveChanges()` inside a loop to insert 100 records. That generates 100 database transactions.
**Solution:** Add the entities to the `context` and call `.SaveChanges()` **only once** at the end of the process.

## 8. Missing Pagination
**Problem:** Calling `.ToList()` on a table with 1 million records. The app runs out of memory and the user waits forever.
**Solution:** Use `.Skip(pageIndex * pageSize).Take(pageSize)` to paginate results.

## 9. Ignoring Async Methods
**Problem:** Using `.ToList()` instead of `.ToListAsync()`.
**Solution:** Always use the async versions (`ToListAsync`, `FirstOrDefaultAsync`, etc.) so you do not block web server threads.

## 10. Complex Logic Inside Queries
**Problem:** Writing custom C# methods inside `.Where()`. EF Core cannot translate that to SQL and sometimes loads the whole table into memory before filtering (Client Evaluation).
**Solution:** Make sure everything inside the query can be translated to SQL. If it is too complex, filter in the database first (with a simple `.Where`) and process the rest in memory (with `AsEnumerable()`).
