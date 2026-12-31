---
tags:
  - leetcode
  - algorithm/binary-search
date: 2026-11-20
url: https://leetcode.com/problems/sell-diminishing-valued-colored-balls/
difficulty: Medium
---
# 1648. Sell Diminishing-Valued Colored Balls

You have an `inventory` of different colored balls, and there is a customer that wants `orders` balls of **any** color.

The customer weirdly values the colored balls. Each colored ball's value is the number of balls **of that color** you currently have in your `inventory`. For example, if you own `6` yellow balls, the customer would pay `6` for the first yellow ball. After the transaction, there are only `5` yellow balls left, so the next yellow ball is then valued at `5` (i.e., the value of the balls decreases as you sell more to the customer).

You are given an integer array, `inventory`, where `inventory[i]` represents the number of balls of the `i`th color that you initially own. You are also given an integer `orders`, which represents the total number of balls that the customer wants. You can sell the balls **in any order**.

Return *the **maximum** total value that you can attain after selling* `orders` *colored balls*. As the answer may be too large, return it **modulo** `10^9 + 7`.

```
Input: inventory = [2,5], orders = 4
Output: 14   (2 + 5 + 4 + 3)

Input: inventory = [3,5], orders = 6
Output: 19   (3 + 2 + 5 + 4 + 3 + 2)
```

Constraints:

- `1 <= inventory.length <= 10^5`
- `1 <= inventory[i] <= 10^9`
- `1 <= orders <= min(sum(inventory[i]), 10^9)`

## Step1

### 1. 手で解いて貪欲を思いつく

例を手で解くと、毎回「いま一番多く残っている色」を売れば最大になりそうだった。

```
inventory = [2,5,6], orders = 4
6 + 5 + 5 + 4 = 20
```

ヒープに残りの数を入れて、最大を pop → 足す → 1 減らして push、を `orders` 回繰り返せばよい。ただし `orders` は最大 10^9 なので、O(orders log n) で TLE になる。**方針は正しいが、1個ずつ取っていては間に合わない。まとめて取る方法が要る**、というところまでは分かった。

### 2. 色ごとに「何個取るか」を決めようとして失敗

大きい色から順に「次に大きい色と同じ高さまで削る」個数を計算して、`orders` から引いていく方法を試した。

```
inventory = [3,5], orders = 6
- 色1 を 5 - 3 = 2 個（5, 4）。残り 4 個
- 色0 を 3 個（3, 2, 1）。残り 1 個
- 色1 を 1 個（3）
→ 3, 2, 1 の 1 を売ってしまい、色1 の 2 を取り損ねる
```

色ごとの個数 C(i) を変数にすると、1色の個数が他の色の個数に左右される。n 個の変数が互いに絡んで、1つずつ決められない。

### 3. 合計値 V を二分探索しようとして失敗

「V を実現するのに必要な最小の個数 C を計算し、C と orders を比べる」形で二分探索しようとした。だが、ちょうど V にできない値があるので、判定が単調にならない。

### 4. ヒントを見て考える

> There is some value k where all balls of value &gt; k are sold, and some, (maybe 0) of balls of value k are sold.

最初は、このような k が必ず存在する理由が分からなかった。色ごとに売れる値段を並べて図にしてみた。

```
inventory = [1,2,3,4,5], orders = 10

5 4 3 2 | 1
4 3 2   | 1
3 2     | 1
2       | 1
1
```

切れ目を引くと「**2 以上は全部売っている**」と分かった。ヒープ貪欲が取るのは、全色の値段を1列に展開した `[5,4,4,3,3,3,2,2,2,2,1,…]` の上位 `orders` 個にすぎない。その `orders` 番目の値を k とすれば、k より大きい値は全部取っていて、k ちょうどの値は一部だけ取っている。このようなk は必ず存在する。

### 5. 判定の向きを間違える

最初は「k 以上の価値の玉を全部売ったときの個数 &gt;= orders」を判定にして、F…F T…T の最初の T を探そうとした。だが k を上げると個数は減るので、実際は T…T F…F になる。`<= orders` に変えると F…F T…T になり、「最初の True」を探す二分探索に乗った。

## 正解の発想との差分

正解に辿り着くためのひねりは2つ:

1. **ヒープ版が何を取っているかを展開して書く** → 全色の値段を1列に並べた上位 `orders` 個を取っているだけ
2. **色ごとの値段を段にした図を描き、横に線を引く** → 線より上（ある値以上）は全部取られていると分かる。変数が「色ごとの個数」から「境目の値 1 つ」に変わる


|         | 自分                        | 正解                                                     |
| ------- | ------------------------- | ------------------------------------------------------ |
| 変数      | 色ごとの個数 C(i)（n 個。互いに絡む）    | 境目の値 k（1 個。各色の個数は `max(0, x - k)` で自動的に決まる）            |
| 二分探索の対象 | 合計値 V（ちょうど作れない値があって単調でない） | 境目 k（「k より大きい値の個数」は k について単調減少）                        |
| 全体の見方   | 色ごとに考える                   | 全色の値段を1列に展開して、上位 `orders` 個を取ると見る。ただし実際には展開せず、個数は式で数える |


- ヒープ貪欲の結果を「展開した列の上位 orders 個」と言い直せれば、境目 k の存在は当たり前になる
- 「1個ずつ取るのが遅い → まとめて取る」と考えたとき、まとめる単位を色ではなく **値段の段（水位）**にすればよかった

## コードで詰まったところ

- **判定の向き**: k を上げると個数が減るので、`count_above(k) <= orders` にしないと F…F T…T にならない
- **等差数列の和**: x, x−1, …, k+1 の和を、最初 `(x-k)*x - (x-k)*(x-k+1)//2` と書いて 1 ずれた
  - m = x − k 個の項から引く量は 0, 1, …, m−1 なので、引く合計は `m*(m-1)/2` が正しい（`m*(m+1)/2` だと 1〜m を引くことになる）
  - 「(初項 + 末項) × 項数 ÷ 2」に当てはめれば `(x + k + 1) * (x - k) // 2` がすぐ出る
  - 検算は項が 1 つ（m = 1）のときでやる。正しい式なら x になる
- **「より大きい」と「以上」**: 数えているのは「k **より大きい**値段の玉」。コメントで「以上」と書くと、境界でまた迷う
- **`left` の初期値**: `left = 1` でも正しい。本当の k が 0 になるのは `orders == sum(inventory)` のときだけで、そのとき k = 1 でも、残り n 個を値段 1 で売ることになり辻褄が合う。考えずに済む `left = 0` のほうが素直

## 自分のコード（AC）

```py
class Solution:
    def maxProfit(self, inventory: list[int], orders: int) -> int:
        inventory.sort()
        MOD = 10**9 + 7
        def num_of_sold_values_more_than(k):
            count = 0
            for init_value in inventory:
                if init_value < k:
                    continue
                # (k + 1) + ... + init_value
                count += init_value - k
            return count

        left = 1
        right = max(inventory)
        while left < right:
            mid = (left + right) // 2
            if num_of_sold_values_more_than(mid) > orders:
                left = mid + 1
            else:
                right = mid

        k = left
        total = 0
        sold = 0
        for x in inventory:
            if x > k:
                # x + (x - 1) + ... + (k + 1)
                total += (x - k) * x - (x - k - 1) * (x - k) // 2
                sold += x - k
        total += k * (orders - sold)
        return total % MOD
```

- `sort()` は順番を使っていないので不要。引数も書き換えてしまう
- 名前は「売った数」ではなく「k より大きい値段の玉の数」なので、`count_balls_above(k)` くらいが合う

## 模範解答

```py
class Solution:
    def maxProfit(self, inventory: list[int], orders: int) -> int:
        MOD = 10**9 + 7

        def count_balls_above(k: int) -> int:
            """値段が k より大きい玉の数（= 水位 k より上を全部売ったときの個数）"""
            return sum(max(0, x - k) for x in inventory)

        # count_balls_above(k) <= orders となる最小の k を探す（k について単調減少）
        left, right = 0, max(inventory)  # count_balls_above(max) = 0 <= orders
        while left < right:
            mid = (left + right) // 2
            if count_balls_above(mid) <= orders:
                right = mid
            else:
                left = mid + 1
        k = left

        total = 0
        sold = 0
        for x in inventory:
            if x > k:
                total += (x + k + 1) * (x - k) // 2  # x + (x-1) + ... + (k+1)
                sold += x - k
        # 残りは値段 k の玉で売る。k が最小なので count_balls_above(k-1) > orders で、
        # 値段 k の玉は残りの個数以上ある
        total += (orders - sold) * k
        return total % MOD
```

- 時間 O(n log max(inventory))。二分探索は約 30 回、1 回の判定が O(n)
- 空間 O(1)

### エッジケース

- `[2,5], 4` → 14（境目 k = 2 の玉を 1 個だけ売る）
- `[3,5], 6` → 19（k = 1。値段 1 の玉は売らない）
- `[1,1,1], 3` → 3（全部売る。`orders == sum`）
- `[1,2,3,4,5], 10` → 30（2 以上をちょうど 10 個売る）
- `[10^9], 10^9` → 和が 64bit 近くまで大きくなる。Python は多倍長なので最後に mod を取るだけでよいが、Java/C++ では long を使い、途中で mod を取る

## 類似問題

- [[koko-eating-bananas/main|875. Koko Eating Bananas]] / [[capacity-to-ship-packages-within-d-days/main|1011. Capacity To Ship Packages Within D Days]]: 答えの値を二分探索し、「その値で条件を満たすか」を O(n) で判定する。単調な判定を作る点が同じ
- [[find-k-pairs-with-smallest-sums/main|373. Find K Pairs with Smallest Sums]]: 「全部展開すると大きすぎる列の上位 k 個」を取る。こちらはペア自体を返すのでヒープで1個ずつ取る。今回は合計だけでよく、k も大きいので、境目を二分探索して式で数える
- [[notes/二分探索|二分探索]]

未着手:

- 378. Kth Smallest Element in a Sorted Matrix
- 668. Kth Smallest Number in Multiplication Table
- 719. Find K-th Smallest Pair Distance