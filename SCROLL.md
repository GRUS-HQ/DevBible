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

---

## Lições de Falhas Históricas (Post-Mortems)

As falhas mais caras da história da computação não foram causadas por bugs exóticos, mas sim por erros básicos que qualquer principiante comete.

### Mariner 1 (1962) - O erro de transcrição (.5 Milhões)
**O que aconteceu:** A NASA perdeu uma sonda espacial porque uma linha horizontal (overbar) foi omitida acidentalmente ao transcrever uma equação matemática para código.
**A lição:** A transcrição é codificação. Um único caractere pode afundar uma missão.

### Ariane 5 (1996) - O overflow de inteiro ( Milhões)
**O que aconteceu:** O foguetão explodiu 37 segundos após o lançamento porque um número de 64 bits (float) foi convertido para 16 bits (integer) e causou overflow. O código tinha sido reutilizado do Ariane 4, onde os valores nunca chegavam a ser tão grandes.
**A lição:** Código reutilizado tem de ser re-testado em novos contextos. Conhece os limites dos teus tipos de dados.

### Knight Capital (2012) - O deploy parcial ( Milhões)
**O que aconteceu:** Um técnico fez o deploy de código novo apenas em 7 de 8 servidores. No 8º servidor, uma flag antiga ativou código obsoleto, gerando 4 milhões de ordens em 45 minutos.
**A lição:** Código morto é uma arma carregada. O processo de deploy faz parte do código.

### AT&T (1990) - O reak esquecido ( Milhões)
**O que aconteceu:** Um reak mal colocado num switch em C causou um efeito dominó que derrubou a rede telefónica americana durante 9 horas.
**A lição:** Uma linha de código, implantada em todo o lado ao mesmo tempo, falha em todo o lado ao mesmo tempo.

### YouTube (2014) - O limite de 32-bit
**O que aconteceu:** O vídeo do PSY (Gangnam Style) estava prestes a atingir 2.147.483.647 visualizações (o limite máximo de um integer de 32 bits). Os engenheiros viram o problema a chegar e fizeram upgrade do sistema para 64 bits antes do colapso.
**A lição:** Os limites matemáticos dos tipos de dados são reais. O melhor bug é aquele que se previne.

**O Padrão:**
Nenhuma destas falhas exigia um PhD para ser causada, nem exigia um PhD para ser apanhada. O que faltou foram **hábitos**: ler o código com atenção, conhecer os tipos de dados, testar o caminho infeliz, apagar código morto e verificar os deploys.
