---
tags:
  - leetcode
date: 2026-10-22
url: https://leetcode.com/problems/lru-cache/
difficulty: Medium
---

# 146. LRU Cache

Design a data structure that follows the constraints of a Least Recently Used (LRU) cache.

Implement the `LRUCache` class:

- `LRUCache(int capacity)` Initialize the LRU cache with positive size `capacity`.

- `int get(int key)` Return the value of the `key` if the key exists, otherwise return `-1`.

- `void put(int key, int value)` Update the value of the `key` if the `key` exists. Otherwise, add the `key-value` pair to the cache. If the number of keys exceeds the `capacity` from this operation, evict the least recently used key.

The functions `get` and `put` must each run in `O(1)` average time complexity.

Example 1:
Input
["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"]
[[2], [1, 1], [2, 2], [1], [3, 3], [2], [4, 4], [1], [3], [4]]
Output
[null, null, null, 1, null, -1, null, -1, 3, 4]

Explanation
LRUCache lRUCache = new LRUCache(2);
lRUCache.put(1, 1); // cache is {1=1}
lRUCache.put(2, 2); // cache is {1=1, 2=2}
lRUCache.get(1); // return 1
lRUCache.put(3, 3); // LRU key was 2, evicts key 2, cache is {1=1, 3=3}
lRUCache.get(2); // returns -1 (not found)
lRUCache.put(4, 4); // LRU key was 1, evicts key 1, cache is {4=4, 3=3}
lRUCache.get(1); // return -1 (not found)
lRUCache.get(3); // return 3
lRUCache.get(4); // return 4

## 解き直し（2026-12-31）: TTL つき

実行せずに、手でトレースしながら書いた。方針は Step1 と同じで、hashmap と双方向連結リストを使う。

### 基本形で間違えた所
- `__init__` で `head` と `tail` をつないでいなかった。最初の `put` で `tail.prev` が `None` なのでエラーになる
    - 空の状態からの最初の `put` を、ポインタ単位でトレースすると気づける
- `put` の最後の `_move_to_tail` は、新しいノードだと `prev` と `next` がないので使えない。`_add_to_tail` に替えようとしたが、その行は `if` / `else` の外にあり、更新のときも通る。更新のときまで `_add_to_tail` にすると、リストがおかしくなり、エラーは出ずに間違った答えを返す
    - 行を書き換える前に、その行を通るのはどの場合かを見る
    - 問題の例には更新がないので、テストケースに自分で足す
- `if key in self.key_to_node[key]` と書いていた。正しくは `if key in self.key_to_node`

トレースの途中で自分で気づけた所

- `_add_to_tail` を実装し忘れていた。
- `_move_to_tail`でポインタの付け替えを一つ忘れていた。
- 先頭のノードを消すときの、ポインタのつなぎ替えの誤り。`_delete_node` に切り出して直した
- リストから消したら hashmap からも消す必要がある。そのために `Node` に `key` を持たせる

### 追加の質問: TTL
> Now each entry should expire after some time. `put` takes a `ttl` in seconds, and `get` should return -1 if the entry has expired. How would you change your design?

### 最初に確認すること
- 容量として数えるのは、期限内の要素だけか、期限切れも含めた全要素か
- 期限切れはいつ消すのか。容量を超えたとき、LRU より先に期限切れを捨てるのか
    - アクセスしたときに消すだけでよいなら heap は不要で、`get` も `put` も `O(1)` のまま
- TTL は全キーで同じか、キーごとに違うか
    - 同じなら、`put` した順がそのまま期限の順になる。`put` した順の連結リストをもう1本持てばよく、heap は不要
- 現在の時刻はどう受け取るか。引数にするとテストしやすい

以下は、全要素を数え、期限切れを先に捨て、TTL がキーごとに違う場合。

### 考えたこと
期限をノードに持たせ、`get` で期限切れなら -1 を返す。期限切れのノードは `get` では消さない。

容量を超えたときに LRU を捨てるだけだと、期限切れが残っているのに有効なキーを捨てることがある。そこで、期限切れを heap で探し、なければ LRU を捨てることにした。

最初の案では、heap に古い記録が残ることを見落としていた。更新や LRU による削除をしても、heap の中の記録は消えない。そのまま使うと次のことが起きる。
- 期限を延ばしたキーが、延ばす前の期限で捨てられる
- LRU として捨てたキーをもう一度消そうとして `KeyError` になる

heap から取り出したときに `key_to_node` を引いて、今も正しい記録かを確かめる。

| `key_to_node` を引いた結果 | 意味 |
|---|---|
| キーがない | すでに削除された |
| キーはあるが、期限が違う | 期限が更新されたか、削除後に入れ直された |
| キーがあり、期限も同じ | 今も正しい記録なので、消してよい |

### 解法: heap で期限切れを探す
`_add_to_end` と `_remove` は Step1 と同じ。`ListNode` には `expires_at` を足す。

```py
class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.key_to_node = {}
        self.expirations = []  # (expires_at, key) の heap。古い記録も残る
        self.head = ListNode()
        self.tail = ListNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def get(self, key: int, now: int) -> int:
        if key not in self.key_to_node:
            return -1
        node = self.key_to_node[key]
        if node.expires_at <= now:
            return -1
        self._remove(node)
        self._add_to_end(node)
        return node.val

    def put(self, key: int, value: int, ttl: int, now: int) -> None:
        expires_at = now + ttl
        if key in self.key_to_node:
            node = self.key_to_node[key]
            node.val = value
            self._remove(node)
        else:
            node = ListNode(key=key, val=value)
            self.key_to_node[key] = node
        node.expires_at = expires_at
        self._add_to_end(node)
        heapq.heappush(self.expirations, (expires_at, key))

        if len(self.key_to_node) > self.capacity:
            node_to_evict = self._pop_expired(now) or self.head.next
            self._remove(node_to_evict)
            del self.key_to_node[node_to_evict.key]
        if len(self.expirations) > 2 * self.capacity:
            self._rebuild_expirations()

    def _pop_expired(self, now: int) -> ListNode | None:
        while self.expirations and self.expirations[0][0] <= now:
            expires_at, key = heapq.heappop(self.expirations)
            node = self.key_to_node.get(key)
            if node and node.expires_at == expires_at:
                return node
        return None

    def _rebuild_expirations(self) -> None:
        self.expirations = [
            (node.expires_at, key) for key, node in self.key_to_node.items()
        ]
        heapq.heapify(self.expirations)
```

- `ttl` は「何秒もつか」なので、期限は `now + ttl`。`expires_at` という名前にすると混同しない
- 期限切れの条件は `expires_at <= now` にそろえる。最初の案では、`get` と `put` で同じ時刻の扱いがずれていた
- heap に `(expires_at, node)` を入れると、期限が同じときにノード同士を比べて `TypeError` になる。`(expires_at, key)` にする

### 古い記録がたまる問題
`heapq` で分かるのは先頭が最小であることだけで、途中の要素は探すのに `O(m)` かかる（m は heap の大きさ）。毎回探して消す代わりに、次のどれかにする。
- 先頭に来たときに読み飛ばす。実装が短い。更新が多いと古い記録がたまるので、heap の大きさが capacity の2倍を超えたら、今あるノードだけで作り直す（上の実装）
- 各キーが heap の何番目かを hashmap に持つ heap を自作する。`O(log n)` で消せるが、要素を入れ替えるたびに位置も更新するので実装が長い
- 平衡二分探索木（Java の `TreeMap` など）を使う。途中の要素も `O(log n)` で消せる

### 計算量
- `get` は heap に触らないので `O(1)`。最初は `get` も `O(log n)` だと思っていた
- `put` はならして `O(log capacity)`。作り直しは1回 `O(capacity)` だが、heap に capacity 回以上 push するごとに1回しか起きない
- Space: `O(capacity)`

## Step1

いくつかの操作がある

- look up by key
- update the order of use
- remove the least recently used one

All of them need to be O(1)

A hash map alone gives O(1) lookup, but it doesn't keep the order. So finding the least recently used key is O(n).
Adding a timestamp to each key still keeps sequential scan, O(n).
Heap: lookup least recently used key based on the most old timestamp. But O(log n)

To keep the order,

- Linked List: the front is the oldest, and the back is the newest. Adding to the back and removing from the front are O(1)
  - But, finding the target key in the list is O(n)

- Using hashmap when finding the exact node of given key, it's O(1)
  - map[int, ListNode]

- Nodes must be able to be removed and rearraged, so it needs to be Doubly Linked List
  - A singly linked list doesn't have previous node.

- When removing the front node, deleting it from the map is also needed.
  - Must be able to extract key information from the node.
  - So each node stores its key.

- Use dummy head and tail nodes to avoid handling special cases for an empty list

```py
class ListNode:
    def __init__(self, key=0, val=0, next=None, prev=None):
        self.key = key
        self.val = val
        self.next = next
        self.prev = prev

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.key_to_node = {}
        self.head = ListNode()
        self.tail = ListNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _add_to_end(self, node) -> None:
        """
        独立したnodeを末尾に挿入する関数
        node1 -> node2 -> node -> tail
              <-       <-      <-
        以上4箇所を繋ぎかえる
        """
        node.prev = self.tail.prev
        node.next = self.tail
        self.tail.prev.next = node
        self.tail.prev = node

    def _remove(self, node):
        # headにもtailにも番兵があるのでnode.prevがNoneかどうかのチェックはいらない
        """
        nodeを独立させる関数
        """
        node.prev.next = node.next
        node.next.prev = node.prev


    def get(self, key: int) -> int:
        if key not in self.key_to_node:
            return -1

        node = self.key_to_node[key]
        self._remove(node)
        self._add_to_end(node)
        return node.val

    def put(self, key: int, value: int) -> none:
        if key in self.key_to_node:
            node = self.key_to_node[key]
            node.val = value
            self._remove(node)
            self._add_to_end(node)
            return

        new_node = ListNode(key=key, val=value)
        self.key_to_node[key] = new_node
        self._add_to_end(new_node)
        if len(self.key_to_node) > self.capacity:
            lru = self.head.next
            self._remove(lru)
            del self.key_to_node[lru.key]
```

### トレースのやり方

関数に責務を分割しておくとトレースもやりやすくなるのでなるべく一回目に書いたときから分割する

操作ごとに、リストの並びを１行で書く

```
  op      list(LRU -> MRU)   return / note
put.1,1      [1]
put.2,2      [1,2]
get.1        [2,1]              1
put.3,3      [2,1,3] -> [1,3]    evict 2
get.2        [1,3]               -1
put.4.4      [1,3,4] -> [3,4]    evict 1
get.1        [3,4]               -1
get.3        [4,4]               3
get.4 ......
```

ポインタの付け替えは\_removeと\_add_to_endを一回ずつだけ確かめる

```
_remove(2): H <=> 1 <=> 2 <=> T
  2.prev.next = 2.next -> 1.next = T
  2.next.prev = 2.prev -> T.prev = 1
  result H <=> 1 <=> T
```

add_to_endも同様に
この２つが正しいと分かれば、あとはこの２つの組み合わせでできている関数のテストが簡単になる

## Step2

## Step3
