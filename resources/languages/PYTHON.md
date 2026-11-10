# Python

Snippets e boas práticas de Python para consulta rápida. Complementa [LEARNING.md](../career/LEARNING.md) (recursos) e [PROJECTS.md](../career/PROJECTS.md) (prática).

## Índice

- [1. enumerate](#1-enumerate)

## 1. enumerate

Quando precisas do índice e do valor no mesmo loop, em vez de manter um contador manual.

```python
frutas = ["maçã", "banana", "laranja"]

for i, fruta in enumerate(frutas):
    print(i, fruta)

# 0 maçã
# 1 banana
# 2 laranja
```

Para listas numeradas a partir de 1:

```python
for i, fruta in enumerate(frutas, start=1):
    print(f"{i}. {fruta}")

# 1. maçã
# 2. banana
# 3. laranja
```

**Notas:**

- Funciona com qualquer iterável (listas, tuplos, strings, generators, ficheiros).
- Devolve um iterador de tuplos `(índice, valor)`, não uma lista — é lazy, sem custo extra de memória.
- Substitui o padrão `contador = 0` + `contador += 1`, que é mais propenso a erros.
- `start` apenas define o valor inicial do índice.

## Ver também

- [LEARNING.md](../career/LEARNING.md) — roadmaps e cursos gratuitos
- [PROJECTS.md](../career/PROJECTS.md) — projetos para praticar
- [GIT.md](../tools/GIT.md) — versionar o código desde o início
