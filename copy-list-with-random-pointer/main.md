---
tags:
  - leetcode
date: 2026-10-19
url: https://leetcode.com/problems/copy-list-with-random-pointer/
difficulty: Medium
---

# 138. Copy List with Random Pointer

A linked list of length `n` is given such that each node contains an additional random pointer, which could point to any node in the list, or `null`.

Construct a deep copy of the list. The deep copy should consist of exactly `n` brand new nodes, where each new node has its value set to the value of its corresponding original node. Both the `next` and `random` pointer of the new nodes should point to new nodes in the copied list such that the pointers in the original list and copied list represent the same list state. None of the pointers in the new list should point to nodes in the original list.

For example, if there are two nodes `X` and `Y` in the original list, where `X.random --> Y`, then for the corresponding two nodes `x` and `y` in the copied list, `x.random --> y`.

Return the head of the copied linked list.

The linked list is represented in the input/output as a list of `n` nodes. Each node is represented as a pair of `[val, random_index]` where:

- `val`: an integer representing `Node.val`

- `random_index`: the index of the node (range from `0` to `n-1`) that the `random` pointer points to, or `null` if it does not point to any node.

Your code will only be given the `head` of the original linked list.

Example 1:
![](https://assets.leetcode.com/uploads/2019/12/18/e1.png)

Input: head = [[7,null],[13,0],[11,4],[10,2],[1,0]]
Output: [[7,null],[13,0],[11,4],[10,2],[1,0]]

Example 2:
![](https://assets.leetcode.com/uploads/2019/12/18/e2.png)

Input: head = [[1,1],[2,1]]
Output: [[1,1],[2,1]]

Example 3:
![](https://assets.leetcode.com/uploads/2019/12/18/e3.png)

Input: head = [[3,null],[3,0],[3,null]]
Output: [[3,null],[3,0],[3,null]]

## Step1

```py
"""
# Definition for a Node.
class Node:
    def __init__(self, x: int, next: 'Node' = None, random: 'Node' = None):
        self.val = int(x)
        self.next = next
        self.random = random
"""

class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        # 最初にnextをコピーする
        original_to_copy = {}
        def copy_next_from(node):
            if node is None:
                return None

            node_copy = Node(node.val)
            original_to_copy[node] = node_copy
            next_copy = copy_next_from(node.next)
            node_copy.next = next_copy
            return node_copy

        head_copy = copy_next_from(head)
        node = head
        while node is not None:
            random = node.random
            random_copy = original_to_copy[random] if random is not None else None
            node_copy = original_to_copy[node]
            node_copy.random = random_copy
            node = node.next

        return head_copy
```

test case
Input: head = [[7,null],[13,0],[11,4],[10,2],[1,0]]

next
7 -> 13 -> 11 -> 10 -> 1

random
7 -> null
13 -> 7
11 -> 1
10 -> 11
1 -> 7

node コピー dictの変化

### 関連問題

- [[clone-graph/main|133. Clone Graph]]：元ノード → コピーの dict で、コピー済みのノードを再利用する。同じ型
- [[linked-list-cycle-ii/main|142. Linked List Cycle II]]：O(1) 空間のために、ポインタの性質を使う技（slow/fast）を型として覚える
- [[reverse-linked-list/main|206. Reverse Linked List]]：next のつなぎ替え。O(1) 版の「挟む」「2本に分ける」で使う操作
- [[merge-two-sorted-list/main|21. Merge Two Sorted Lists]]：dummy を使って新しいリストを組む

### clone-graphを参考にするとこう書くこともできる

key point: 関数は「元のノードを渡すと、そのノードのコピーを必ず1つだけ返す」という契約で作っている

- 初めて呼ばれたとき：x' を作り、dict に登録して返す
- 2回目以降：dict にある x' をそのまま返す（新しく作らない）

元のノード1つにつき、コピーは1つだけになる（冪等）

```py
def clone(node):
    if node is None:
        return None
    if node in original_to_copy:
        return original_to_copy[node]

    node_copy = Node(node.val)
    # 先にdictに登録する
    original_to_copy[node] = node_copy
    node_copy.next = clone(node.next)
    node_copy.random = clone(node.random)
    return node_copy
```

### 完全ループ版

```py
class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        if head is None:
            return None

        head_copy = Node(head.val)
        node_to_copy = {head: head_copy}
        tail = head_copy
        node = head.next
        while node is not None:
            node_copy = Node(node.val)
            node_to_copy[node] = node_copy
            tail.next = node_copy
            tail = tail.next
            node = node.next

        node = head
        while node is not None:
            random = node.random
            node_copy = node_to_copy[node]
            random_copy = node_to_copy[random] if random is not None else None
            node_copy.random = random_copy
            node = node.next

        return head_copy
```

nextもrandomと同じくdictから引くようにすれば簡単にできる

```py
class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        node_to_copy = {None: None}
        node = head
        while node is not None:
            node_copy = Node(node.val)
            node_to_copy[node] = node_copy
            node = node.next

        node = head
        while node is not None:
            node_copy = node_to_copy[node]
            node_copy.random = node_to_copy[node.random]
            node_copy.next = node_to_copy[node.next]
            node = node.next

        return node_to_copy[head]
```

### 最適解

計算量で最適：挟み込み（時間 O(n)、追加の空間 O(1)）

```py
class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        if head is None:
            return None

        # 1. Insert each copy right after its original: A -> A' -> B -> B'
        node = head
        while node is not None:
            node.next = Node(node.val, node.next)
            node = node.next.next

        # 2. Set random: the copy of X is X.next
        node = head
        while node is not None:
            if node.random is not None:
                node.next.random = node.random.next
            node = node.next.next

        # 3. Split into the original list and the copied list
        head_copy = head.next
        node = head
        while node is not None:
            node_copy = node.next
            node.next = node_copy.next
            node_copy.next = node_copy.next.next if node_copy.next is not None else None
            node = node.next
        return head_copy
```

## Step2

## Step3
