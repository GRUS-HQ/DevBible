# Linked Lists

![Image](../images/linkedLists.png)

Essential patterns for solving linked list problems in technical interviews.

## Index

- [1. Dummy Head](#1-dummy-head)
- [2. Reverse a List](#2-reverse-a-list)
- [3. Fast & Slow Pointers](#3-fast--slow-pointers)
- [4. Cycle Detection](#4-cycle-detection)
- [5. Remove Nth Node From End](#5-remove-nth-node-from-end)
- [6. Merge Two Sorted Lists](#6-merge-two-sorted-lists)
- [7. Palindrome Check](#7-palindrome-check)
- [8. Intersection Point](#8-intersection-point)
- [9. Reverse in K-Groups](#9-reverse-in-k-groups)
- [10. LRU Cache](#10-lru-cache-least-recently-used)

## 1. Dummy Head
**Complexity:** O(1) for head insertions/removals.
**Description:** Use a "fake" node (dummy) that points to the real start of the list. It eliminates the need to treat the head as a special case.

## 2. Reverse a List
**Complexity:** O(n) time, O(1) space.
**Description:** Reverse the list by changing the pointers (`prev`, `curr`, `next`). Fundamental for many other problems.

## 3. Fast & Slow Pointers
**Complexity:** O(n).
**Description:** Two pointers (`slow` moves 1 step, `fast` moves 2). Useful for finding the middle of the list, detecting cycles, etc.

## 4. Cycle Detection
**Complexity:** O(n).
**Description:** Use the Fast & Slow pattern (Floyd's Algorithm). If they meet, there is a cycle. A second pass is then used to find the node where the cycle starts.

## 5. Remove Nth Node From End
**Complexity:** O(n) in a single pass.
**Description:** Use two pointers with a distance of `n` between them. When `fast` reaches the end, `slow` is exactly on the node to remove.

## 6. Merge Two Sorted Lists
**Complexity:** O(n + m).
**Description:** Interleave two sorted lists using a Dummy Head node to safely build the new list.

## 7. Palindrome Check
**Complexity:** O(n) time, O(1) space.
**Description:** Find the middle (Fast & Slow), reverse the second half, and compare it with the first half.

## 8. Intersection Point
**Complexity:** O(n + m).
**Description:** Two pointers traverse the lists. When one reaches the end, it jumps to the head of the other list. If there is an intersection, they will meet.

## 9. Reverse in K-Groups
**Complexity:** O(n).
**Description:** Split the list into blocks of size `K`, reverse each block individually, and then link them back together.

## 10. LRU Cache (Least Recently Used)
**Complexity:** O(1) for `get` and `put`.
**Description:** Combine a `Dictionary` (for O(1) access) with a **Doubly Linked List** (to maintain usage order and allow O(1) removals).
