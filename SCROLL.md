# Scroll

## Documentação do Projeto

Cada pasta (ou a raiz) deve conter um ficheiro `.md` que descreva cada ficheiro e bloco de código que contém. Serve de guia para outros developers perceberem rapidamente a estrutura e o propósito do projeto.

## Cabeçalhos dos Ficheiros

Cada ficheiro deve começar com um cabeçalho que resuma: o que contém, para que serve e a que se liga. Assim é mais fácil perceber o papel de cada ficheiro sem ler o código todo.

## Desacoplamento por Camadas

Ao construir um sistema, divide-o no máximo de camadas independentes possível. Cada camada não deve ter dependência direta das outras. Assim, qualquer camada pode ser removida ou desligada sem quebrar o resto — útil para debug, scaling ou substituição de partes de forma independente.
