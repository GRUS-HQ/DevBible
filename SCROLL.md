# Scroll

## Documentação do Projeto

Cada pasta (ou a raiz) deve conter um ficheiro `.md` que descreva cada ficheiro e bloco de código que contém. Serve de guia para outros developers perceberem rapidamente a estrutura e o propósito do projeto.

## Cabeçalhos dos Ficheiros

Cada ficheiro deve começar com um cabeçalho que resuma: o que contém, para que serve e a que se liga. Assim é mais fácil perceber o papel de cada ficheiro sem ler o código todo.

## Desacoplamento por Camadas

Ao construir um sistema, divide-o no máximo de camadas independentes possível. Cada camada não deve ter dependência direta das outras. Assim, qualquer camada pode ser removida ou desligada sem quebrar o resto — útil para debug, scaling ou substituição de partes de forma independente.


---

## Curiosidades (C)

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
