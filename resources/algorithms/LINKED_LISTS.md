# Linked Lists (Listas Ligadas)

![Imagem](../images/linkedLists.png)

Padrões essenciais para resolver problemas com listas ligadas em entrevistas técnicas.

## Índice

- [1. Dummy Head](#1-dummy-head)
- [2. Reverse a List](#2-reverse-a-list)
- [3. Fast & Slow Pointers](#3-fast--slow-pointers)
- [4. Cycle Detection](#4-cycle-detection)
- [5. Remove Nth Node From End](#5-remove-nth-node-from-end)
- [6. Merge Two Sorted Lists](#6-merge-two-sorted-lists)
- [7. Palindrome Check](#7-palindrome-check)
- [8. Intersection Point](#8-intersection-point)
- [9. Reverse in K-Groups](#9-reverse-in-k-groups)
- [10. LRU Cache](#10-lru-cache)

## 1. Dummy Head
**Complexidade:** O(1) para inserções/remoções na cabeça.
**Descrição:** Usar um nó "falso" (dummy) que aponta para o início real da lista. Elimina a necessidade de tratar a cabeça como um caso especial.

## 2. Reverse a List
**Complexidade:** O(n) tempo, O(1) espaço.
**Descrição:** Inverter a lista alterando os ponteiros (`prev`, `curr`, `next`). Fundamental para vários outros problemas.

## 3. Fast & Slow Pointers
**Complexidade:** O(n).
**Descrição:** Dois ponteiros (`slow` avança 1, `fast` avança 2). Útil para encontrar o meio da lista, detetar ciclos, etc.

## 4. Cycle Detection
**Complexidade:** O(n).
**Descrição:** Usar o padrão Fast & Slow (Algoritmo de Floyd). Se eles se encontrarem, há um ciclo. Usa-se depois outra passagem para encontrar o nó onde o ciclo começa.

## 5. Remove Nth Node From End
**Complexidade:** O(n) numa única passagem.
**Descrição:** Usar dois ponteiros com uma distância de `n` entre eles. Quando o `fast` chega ao fim, o `slow` está exatamente no nó a remover.

## 6. Merge Two Sorted Lists
**Complexidade:** O(n + m).
**Descrição:** Intercalar duas listas ordenadas usando um nó Dummy Head para construir a nova lista de forma segura.

## 7. Palindrome Check
**Complexidade:** O(n) tempo, O(1) espaço.
**Descrição:** Encontrar o meio (Fast & Slow), inverter a segunda metade, e comparar com a primeira metade.

## 8. Intersection Point
**Complexidade:** O(n + m).
**Descrição:** Dois ponteiros percorrem as listas. Quando um chega ao fim, salta para a cabeça da outra lista. Se houver interseção, vão encontrar-se.

## 9. Reverse in K-Groups
**Complexidade:** O(n).
**Descrição:** Dividir a lista em blocos de tamanho `K`, inverter cada bloco individualmente e voltar a ligá-los.

## 10. LRU Cache (Least Recently Used)
**Complexidade:** O(1) para `get` e `put`.
**Descrição:** Combinar um `Dictionary` (para acesso O(1)) com uma **Doubly Linked List** (para manter a ordem de utilização e permitir remoções O(1)).
