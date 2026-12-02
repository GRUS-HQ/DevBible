# Python

Python snippets and best practices for quick reference. Complements [LEARNING.md](../career/LEARNING.md) (resources) and [PROJECTS.md](../career/PROJECTS.md) (practice).

## Index

- [1. enumerate](#1-enumerate)

## 1. enumerate

When you need both the index and the value in the same loop, instead of keeping a manual counter.

```python
fruits = ["apple", "banana", "orange"]

for i, fruit in enumerate(fruits):
    print(i, fruit)

# 0 apple
# 1 banana
# 2 orange
```

For lists numbered from 1:

```python
for i, fruit in enumerate(fruits, start=1):
    print(f"{i}. {fruit}")

# 1. apple
# 2. banana
# 3. orange
```

**Notes:**

- Works with any iterable (lists, tuples, strings, generators, files).
- Returns an iterator of `(index, value)` tuples, not a list — it is lazy, with no extra memory cost.
- Replaces the `counter = 0` + `counter += 1` pattern, which is more error-prone.
- `start` only sets the initial value of the index.

## See also

- [LEARNING.md](../career/LEARNING.md) — roadmaps and free courses
- [PROJECTS.md](../career/PROJECTS.md) — projects to practice
- [GIT.md](../practices/GIT.md) — version your code from the start
