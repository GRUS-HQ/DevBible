---
title: C
description: Snippets and curiosities about the C programming language.
category: languages
tags:
  - c
  - snippets
level: intermediate
prerequisites: []
applies_to: c
last_reviewed: 2026-12-03
sources: []
---

# C

Snippets and curiosities about C.

## Index

- [Curiosities](#curiosities)

## Curiosities

### printf() Return Value

printf() returns an int with the number of characters written to the screen (excluding the \0 terminator). Almost nobody uses that value, but it comes in handy for:

- Detecting write errors (negative return).
- Counting bytes already written without strlen.
- Aligning output without manual calculations.

```c
int n = printf("Hello\n");  // n == 6
```

If the output goes to a file/pipe and fails, printf returns a negative value — it is worth checking in code that runs outside the terminal.
