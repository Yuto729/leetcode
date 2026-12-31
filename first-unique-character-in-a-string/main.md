## Step1
なんかLRUっぽいなと思いつつLRUのような実装は思いつかないので正攻法で.
文字をキーとしてValueにインデックスをリストでつなげていけば良さそう. 丁寧に場合分けを書いてAccept.
計算量: O(n)

```py
class Solution:
    def firstUniqChar(self, s: str) -> int:
        if not s:
            return -1
        
        char_to_indices = defaultdict(list)
        for i, c in enumerate(s):
            char_to_indices[c].append(i)
        
        first_index = -1
        for c, index_list in char_to_indices.items():
            if len(index_list) > 1:
                continue
            
            if len(index_list) == 0:
                continue
            
            if first_index == -1:
                first_index = index_list[0]
                continue

            first_index = min(first_index, index_list[0])
            
        return first_index
```

簡略化
```py
class Solution:
    def firstUniqChar(self, s: str) -> int:
        char_to_count = defaultdict(int)
        for c in s:
            char_to_count[c] += 1

        for i, c in enumerate(s):
            if char_to_count[c] == 1:
                return i
        
        return -1
```

## Step2 他の人のコード・コメントを読む
LRUライク

1-passでできるか（想定ケース: 文字列がストリーミングで流れてきた場合に1回見るだけで済ませたい）

https://discord.com/channels/1084280443945353267/1233603535862628432/1238208008182562927
文字列を二回走査するとしたらStep1の手法でいいが, 1回しか走査しないとしたらループ間で何を引き継いだらいいか？
=> すでに出た文字を格納するオブジェクトと1回しか出てきていない文字とそのインデックスを格納したオブジェクトがあれば判断できそう.

計算量: O(n)
```py
class Solution:
    def firstUniqChar(self, s: str) -> int:
        # すでに登場した文字を格納する
        seen = set()
        # 文字とインデックスを管理するDict
        char_to_index = OrderedDict()
        for i, c in enumerate(s):
            if c in seen:
                if c in char_to_index:
                    del char_to_index[c]
                continue
            
            char_to_index[c] = i
            seen.add(c)

        if char_to_index:
            # list(char_to_index.values())[0]でも良いが以下のように書くとポインタを進めるだけになる.
            return next(iter(char_to_index.values()))

        return -1
```
以上の実装では`OrderedDict`を用いた. `OrderedDict`はhashtableと双方向LinkedListを用いたデータ構造で, hashtableにはキーとLinkedListへのポインタを格納している. 挿入された順序はLinkedListで管理している.

以下参考：Python3.7から辞書の追加順序が保存されるらしいので`OrderedDict`は使わなくて良さそう.
https://discord.com/channels/1084280443945353267/1195700948786491403/1231538588529852426

想定フォローアップ質問
1. ストリーミングで流れてくる場合 => 1passの解法
2. k番目のユニーク文字を返す => 上記の実装でk回nextで進める.

1passを実装するにあたって文字をキューに入れて2回以上出現する文字を取り除いていくやり方もある
https://github.com/colorbox/leetcode/pull/29/changes/BASE..48f2749be9c4ec78c6f24c887880e34c7206f678#r1861430039

## Step3
1passで解く

```py
class Solution:
    def firstUniqChar(self, s: str) -> int:
        char_to_index = {}
        seen = set()
        for i, c in enumerate(s):
            if c in char_to_index:
                del char_to_index[c]
                continue
                
            if c in seen:
                continue

            char_to_index[c] = i
            seen.add(c)
        if char_to_index:
            return next(iter(char_to_index.values()))

        return -1
```
### 1pass（ストリーム）をハッシュマップ + 双方向リストで書く

Step2・Step3 は `OrderedDict` や `dict` の挿入順に頼っている。言語に依らず書くなら、中身を自分で作る。

- 文字 → 双方向リストのノード、を dict で持つ。リストには「1回だけ出た文字」を出た順に並べる
- 2回目が来たら、dict でノードを引いて O(1) でリストから外す。3回目以降は `seen_twice` で弾く
- 答えはリストの先頭。番兵（`head` / `tail`）を置くと、外すときの端の場合分けが要らない
- 検索を O(1) でやりたいが順序も管理したい → dict + 双方向リスト。LRU Cache と同じ形（違うのはノードの動かし方だけ。LRU はアクセスで末尾へ移し、あふれたら先頭を捨てる）

時間: 1文字 O(1)、全体 O(n)。空間: O(k)（k は文字の種類）

```py
class Node:
    def __init__(self, char: str = "", index: int = -1):
        self.char = char
        self.index = index
        self.prev: Node | None = None
        self.next: Node | None = None


class FirstUniqueStream:
    def __init__(self):
        self.head = Node()  # 番兵
        self.tail = Node()  # 番兵
        self.head.next = self.tail
        self.tail.prev = self.head
        self.char_to_node: dict[str, Node] = {}
        self.seen_twice: set[str] = set()
        self.index = 0

    def _append(self, node: Node) -> None:
        last = self.tail.prev
        last.next = node
        node.prev = last
        node.next = self.tail
        self.tail.prev = node

    def _remove(self, node: Node) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def add(self, c: str) -> None:
        if c in self.char_to_node:
            self._remove(self.char_to_node.pop(c))
            self.seen_twice.add(c)
        elif c not in self.seen_twice:
            node = Node(c, self.index)
            self.char_to_node[c] = node
            self._append(node)
        self.index += 1

    def first_unique_index(self) -> int:
        if self.head.next is self.tail:
            return -1
        return self.head.next.index


class Solution:
    def firstUniqChar(self, s: str) -> int:
        stream = FirstUniqueStream()
        for c in s:
            stream.add(c)
        return stream.first_unique_index()
```
