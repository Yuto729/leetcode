---
tags:
  - leetcode
date: 2026-10-25
url: https://leetcode.com/problems/course-schedule-ii/
difficulty: Medium
---

#210. Course Schedule II

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [ai, bi]` indicates that you must take course `bi` first if you want to take course `ai`.

- For example, the pair `[0, 1]`, indicates that to take course `0` you have to first take course `1`.

Return the ordering of courses you should take to finish all courses. If there are many valid answers, return any of them. If it is impossible to finish all courses, return an empty array.

Example 1:
Input: numCourses = 2, prerequisites = [[1,0]]
Output: [0,1]
Explanation: There are a total of 2 courses to take. To take course 1 you should have finished course 0. So the correct course order is [0,1].

Example 2:
Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,2,1,3]
Explanation: There are a total of 4 courses to take. To take course 3 you should have finished both courses 1 and 2. Both courses 1 and 2 should be taken after you finished course 0.
So one correct course order is [0,1,2,3]. Another correct ordering is [0,2,1,3].

Example 3:
Input: numCourses = 1, prerequisites = []
Output: [0]

Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]] 1を取る前に0を取らないといけない、2を取る前に0を取らないといけない
Output: [0,2,1,3]

## まとめ（後で読む用）

- 位置づけ: トポロジカルソート。[[leetcode/course-schedule/main|Course Schedule]]（取れるかどうか）の順番を返す版。[[leetcode/notes/グラフ|グラフ]]
- 覚える解法: Kahn 法（入次数が 0 のものから BFS）。閉路は `len(order) != numCourses` で分かる
- もう1つ: DFS の帰りがけ順を逆にする。再帰が深くなる（最大 numCourses = 2000 段、Python の既定の上限は 1000）ので、面接では Kahn 法を選ぶ理由として言える
- 名前はアルゴリズムの言葉（`node`, `neighbor`, `in_degree`）にそろえる。問題の言葉（course）と混ぜない
- 学び
  - 書き終えたら、トレースの前に変数名のチェック（定義の一覧と照合）。`course` と `node_to_indegree` の誤りはこれで見つかる
  - トレースは、コードの式を写してから値を書く。結果から書くと意図の説明になり、`queue.append(node)` の誤りを素通りする
  - 残り10分でトレースに入る。今回は32秒しか残らなかった

## Step1（初見の思考過程）

45分の模擬面接の形式で解いた（ヒントなし、44分）。

### 1. 例を図にする

`numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]`

```
dependency map
0 -> 1
0 -> 2
1 -> 3
2 -> 3

0 -> 1
|    |
v    v
2 -> 3
```

- 0 から始められる。0 の次は 1 か 2。1 を選ぶ → 次は 2 → 3
- `0 -> 1 -> 2 -> 3` が答えの1つ → トポロジカルソートだと気づいた

### 2. 入次数で手で動かす

```
adjacent list        in_degree
0: 1, 2              0: 0
1: 3                 1: 1
2: 3                 2: 1
                     3: 2
```

- 入次数が 0 のノードから始められる
- 0 を選ぶ → order=[0]。0 の隣（1, 2）の入次数を 1 減らす → 1:0, 2:0, 3:2
- 1 を選ぶ → order=[0,1]。3:1
- 2 を選ぶ → order=[0,1,2]。3:0
- 3 を選ぶ → order=[0,1,2,3]

### 3. 手順にまとめる

1. 隣接リストと入次数を作る
2. 入次数が 0 のノードをキューに入れる
3. キューが空になるまで繰り返す
4. ノードを取り出して order に足す
5. 隣の入次数を減らし、0 になったらキューに入れる

- 時間 O(V + E)（V = numCourses、E = len(prerequisites)）
- 空間: 最初は「隣接リストが O(V·E)」と答えた。面接官に「隣接リストの要素は全部でいくつか」と聞かれ、各辺がちょうど1回入るので O(E)。入次数、キュー、order が O(V) で、合わせて O(V + E)
- 全部取れるか: `len(order) == numCourses`。閉路があると、閉路上のノードの入次数が 0 にならず order に入らない

### 4. テストケース

```
1, []               -> [0]
2, [[0,1]]          -> [1,0]
2, [[0,1],[1,0]]    -> []
3, [[0,1]]          -> [1,0,2]
4, [[0,1],[2,3]]    -> [1,0,3,2]
```

最初は `[[0,1]]` → `[0,1]` と向きを逆にしていた。`[a, b]` は「b を先に取る」。面接官に聞かれて直した。複数の正解があるケースは、どれでも正しい順ならよい（例: `[1,2,0]`）。

### 5. 最初のコード（動かない）

```py
class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        adjcent_list = defaultdict(list)
        node_to_in_degree = defaultdict(int)
        for req in prerequisites:
            adjcent_list[req[1]].append(req[0])
            node_to_in_degree[req[0]] += 1

        queue = deque([node for node in range(numCourses) if node_to_in_degree[course] == 0])
        order = []
        while queue:
            node = queue.popleft()
            order.append(node)
            for neighbor in adjcent_list[node]:
                node_to_indegree[neighbor] -= 1
                if node_to_indegree[neighbor] == 0:
                    queue.append(node)

        if len(order) != numCourses:
            return []

        return order
```

誤りは3つ

1. `node_to_in_degree[course]` → `node`（未定義の名前。問題の言葉とグラフの言葉が混ざった）
2. `node_to_indegree` → `node_to_in_degree`（定義と綴りが違う）
3. `queue.append(node)` → `neighbor`（1 と 2 だけ直しても、`2, [[0,1]]` で `[1, 1]` を返す）

### 6. そのとき書いたトレース（意図の説明になっていた）

```
numCourses = 2, prerequisites = [[0,1]] -> [1,0]
adjcent_list = {1:0}
in degree = {0:1, 1:[0]}
queue = [1]

pop 1 and order = [1], neighbor = 0
degree = {0:0} -> queue = [0]      <- コードは append(node) なので、実際は queue = [1]

pop 0 and order = [1,0]
```

結果（queue = [0]）を頭の中の意図から書いたので、3 の誤りを素通りした。名前の違い（1, 2）も見ていなかった。

### 7. あとで書き直したトレース（コードと一対一）

```
変数名のチェック
定義: adjcent_list, node_to_in_degree, req, queue, node, order, neighbor
12行 course            -> 定義に無い x -> node に直す
18行 node_to_indegree  -> 定義に無い x -> node_to_in_degree に直す

入力: numCourses=2, prerequisites=[[0,1]]   期待: [1, 0]
for req=[0,1]
  adjcent_list[req[1]].append(req[0])  -> adjcent_list={1:[0]}
  node_to_in_degree[req[0]] += 1       -> node_to_in_degree={0:1}
queue = [node for node in range(2) if node_to_in_degree[node]==0] -> [1]
order = []
while queue=[1] T | node = popleft() = 1 | order.append(node) -> [1]
  for neighbor in adjcent_list[1]=[0] | neighbor=0
    node_to_in_degree[neighbor] -= 1   -> {0:0}
    node_to_in_degree[0]==0 T
    queue.append(node) = append(1)     -> queue=[1]   <- 0 のはず。x
```

最初の1ケースだけ一対一で追い、残りのケースは最初に通らなかった分岐（閉路のときの最後の if）だけを確かめる。

### 8. 直したコード（BFS）

```py
class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        adjcent_list = defaultdict(list)
        node_to_in_degree = defaultdict(int)
        for req in prerequisites:
            adjcent_list[req[1]].append(req[0])
            node_to_in_degree[req[0]] += 1

        queue = deque([node for node in range(numCourses) if node_to_in_degree[node] == 0])
        order = []
        while queue:
            node = queue.popleft()
            order.append(node)
            for neighbor in adjcent_list[node]:
                node_to_in_degree[neighbor] -= 1
                if node_to_in_degree[neighbor] == 0:
                    queue.append(neighbor)

        if len(order) != numCourses:
            return []

        return order
```

## Step2（DFS の解法）

```py
class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        adjacent_list = defaultdict(list)
        for req in prerequisites:
            adjacent_list[req[1]].append(req[0])

        order = []
        visited = set()
        visiting = set()
        def dfs(node):
            if node in visiting:
                return True

            if node in visited:
                return False

            visiting.add(node)
            for neighbor in adjacent_list[node]:
                has_cycle = dfs(neighbor)
                if has_cycle:
                    return True

            visiting.remove(node)
            order.append(node)
            visited.add(node)
            return False

        for node in range(numCourses):
            has_cycle = dfs(node)
            if has_cycle:
                return []

        return order[::-1]
```

```
1 -> 0
|    |
v    v
2 -> 3

帰りがけ順（order）: 3, 0, 2, 1 → 逆にして 1, 2, 0, 3
```

### 帰りがけ順を逆にするとトポロジカル順になる理由

最初に書いたのは「帰りがけに入れる = ある経路について依存が考慮された順番でノードが入る。実際の順番は依存の逆順」。方向は合っているが、1段抜けていた。詳しくすると:

- 辺 `u -> v` について、`dfs(u)` が終わる時点で、v は必ず order に入っている。だから v は u より先に order に入り、逆順にすると u が v より前に来る
- v がすでに入っている理由は、`dfs(u)` が v にたどり着いた段階で、v が次の3つのどれかだから
  - visited: もう order に入っている
  - 未訪問: `dfs(v)` が呼ばれ、u より先に終わって order に入る
  - visiting: v から u への道があるということなので閉路になる（`[]` を返すので考えなくてよい）

### 注意: 再帰の深さ

`0 -> 1 -> ... -> 1999` の一本道だと、再帰が 2000 段になる。Python の既定の上限は 1000 なので、手元では `RecursionError` で落ちた。`sys.setrecursionlimit` で上げるか、スタックで反復に書き直す。Kahn 法ならこの問題は起きない。

## Step3
