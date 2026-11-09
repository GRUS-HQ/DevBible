# C

Snippets e curiosidades de C.

## Índice

- [Curiosidades](#curiosidades)

## Curiosidades

### Retorno de printf()

printf() devolve um int com o número de caracteres escritos no ecrã (sem o terminador \0). Quase ninguém usa esse valor, mas dá jeito para:

- Detetar erros de escrita (retorno negativo).
- Contar bytes já escritos sem strlen.
- Alinhar output sem cálculos manuais.

```c
int n = printf("Olá\n");  // n == 4
```

Se o output for para um ficheiro/pipe e falhar, printf devolve um valor negativo - vale a pena verificar em código que corre fora do terminal.
