---
tags:
  - leetcode
date: 2026-10-24
url: https://leetcode.com/problems/maximum-product-subarray/
difficulty: Medium
---

# 152. Maximum Product Subarray

Given an integer array `nums`, find a subarray that has the largest product, and return the product.

The test cases are generated so that the answer will fit in a 32-bit integer.

Note that the product of an array with a single element is the value of that element.

Example 1:
Input: nums = [2,3,-2,4]
Output: 6
Explanation: [2,3] has the largest product 6.

Example 2:
Input: nums = [-2,0,-1]
Output: 0
Explanation: The result cannot be 2, because [-2,-1] is not a subarray.

## まとめ（後で読む用）

- **位置づけ**: [[leetcode/notes/部分配列系問題のパターン|部分配列系問題のパターン]] の「連続部分配列の最良を1つ」→ **Kadane**
- **覚える解法**: j で終わる積の**最大と最小**を持つ Kadane（解法1）。積は負の数で大小が反転するので、最小も持つ
- **覚えない解法**: 左右からの積（解法2）、0 で区切って prefix の比（解法3）
- **学び**
  - 部分配列は「差で作る（prefix）」と「伸ばして作る（Kadane）」の2択を両方1分ずつ試す。差で作るには逆演算が要り、積の 0 で崩れる
  - 場合分けが増えたら、符号で分けずに**候補を全部並べて max と min を取る**
  - 案を直すための「つぎはぎ」（0 で区切る）を思いついたら、もう一方の作り方と比べる合図。境界の処理が少ないほうを選ぶ

## Step1（初見の思考過程）

テストケース

```
nums = [2, 3, -2, 4] → 6 （[2, 3]）
nums = [-2, 0, -1] → 0
nums = [-10, -1, 0] → 10
nums = [2, 3, -2, -4] → 48
nums = [-1, 2, 3, -2, 4] → 48
```

部分配列 -> prefix, window, DP, 二分探索
連続なのでprefixかwindowで考える

マイナスがあるから単調ではない

P(i,j) = nums[i] ~ nums[j]の積と定義する
n = len(nums)
P(i,j) = P(0,j) / P(0,i-1) if P(k,i-1) kはi未満で領域内に0が出てこない一番小さい
インデックス

上記の考え方は0があると崩れる。-> まず0で配列を区切って分割統治すればいいのでは？
0を間に含むと必ず0になるので、配列全体に0が含まれるかどうか分かった時点で個別に計算して得られる情報量はそれ以上ない
nums = [-1, 2, 3, 0, -2, 0, 4, 6] → 24
-> [-1,2,3] [-2] [0,4,6] になる

それぞれでP(i,j) = P(0,j) / P(0,i-1)の最大値を求める。
ただ、これだとO(N^2)になってしまうので、O(N)にしたい。

一回のループで、各jについて、jで終わるsubarrayのproductが最大になることを考える
積じゃなくて和の場合だと、符号に関係なくこれまでみた中で一番小さい累積を引けばいいけど、今回の場合はP(0,j)が負なら、負の中で一番大きい（つまり0に小さい）i; P(0,i - 1)を探さないといけないが、正なら正の中で一番小さいものを探す必要がある。よく考えたら符号が等しい中で絶対値が一番小さいものを保持しておけばいいのか。プラス用マイナス用の二種類の変数があればいける。

ここで詰まってメタなヒントをもらった（場合分けが増えたら持ち物を見直す、j−1 で終わる何を持ち越せば足りるか）。
`[-2, 3, -4]` の答え 24 は、j=1 で終わる部分配列のうち**最小**の `[-2, 3]`（-6）から作られる → 最大と最小の両方が要る。

- nums[j]自体
- j-1で終わる最大 x nums[j]
- j-1で終わる最小 x nums[j]

### 最初に書いたコード（動かない）

```py
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        def split_by_zero(nums):
            splitted = []
            start = 0
            end = 0
            i = 0
            while i < len(nums):
                if nums[i] == 0:
                    end = i - 1
                    while nums[i] == 0 and i < len(nums):
                        i += 1

                    splitted.append((start, end))
                    start = i
                    continue

                i += 1
            return splitted

        def max_product_of(nums):
            # numsにはzeroが含まれない
            min_product_plus = 1
            max_product_minus = -1
            current_product = 1
            max_product = 1
            for num in nums:
                # nums[i] = numとして、nums[:i + 1] / nums[:j] = p(j, i)の最大値を計算する
                current_product *= num
                if current_product > 0:
                    max_product = max(max_product, current_product // min_product_plus)
                    min_product_plus = min(current_product, min_product_plus)
                else:
                    max_product = max(max_product, current_product // max_product_minus)
                    max_product_minus = max(current_product, max_product_minus)

            return max_product
```

なぜだめか（発想は正しく、境界の処理が足りない）

- `split_by_zero`
  - `while nums[i] == 0 and i < len(nums)` は範囲の確認が後なので、末尾が 0 だと配列の外を読む
  - 0 に当たったときだけ区間を追加するので、最後の区間が入らない。先頭が 0 だと空の区間 `(0, -1)` が入る
  - 添字の組を返すが、`max_product_of` は配列を受け取るので型が合わない
- `max_product_of`
  - `max_product_minus = -1` だと、まだ負の prefix が無いのに -1 があることになる（`[-2]` で `-2 // -1 = 2` を返す。正解は -2）
  - `max_product = 1` だと、負の数1つだけの区間で答えが負になる場合を扱えない（初期値は `-inf`）
  - 負の prefix がまだ無いときは、prefix そのもの（左端が区間の先頭）が候補になる
- 全体
  - 区間ごとの答えをまとめていない
  - 0 があれば答えは少なくとも 0（`[-2, 0, -1]` → 0）

## Step2（解法の整理）

### 解法1: Kadane（最大と最小を持つ）— 覚える

j で終わる部分配列の積は、次の3つのどれかから作られる。

- `num` だけで始め直す
- j−1 で終わる最大 × `num`
- j−1 で終わる最小 × `num`（`num` が負なら最小が最大に化ける）

3つの max と min を取れば、符号で場合分けしなくてよい。`num = 0` なら3つとも 0 になり、自然にリセットされる（0 で区切る処理は要らない）。

```py
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        current_max = current_min = best = nums[0]
        for num in nums[1:]:
            candidates = (num, current_max * num, current_min * num)
            current_max, current_min = max(candidates), min(candidates)
            best = max(best, current_max)

        return best
```

落とし穴: `current_max` を先に上書きしてから `current_min` を計算すると、新しい値を使ってしまう。候補を先に作ってから同時に更新する。

```
nums = [2, 3, -2, 4]

num   候補 (num, max*num, min*num)   current_max  current_min  best
2     （初期値）                        2            2            2
3     (3, 6, 6)                         6            3            6
-2    (-2, -12, -6)                     -2           -12          6
4     (4, -8, -48)                      4            -48          6

nums = [-2, 3, -4]（最小が効く例）

num   候補                             current_max  current_min  best
-2    （初期値）                        -2           -2           -2
3     (3, -6, -6)                       3            -6           3
-4    (-4, -12, 24)                     24           -12          24
```

時間 O(n)、空間 O(1)。

### 解法2: 左右からの積 — 覚えない

0 を含まない区間で、負の数が偶数個なら区間全体が最大。奇数個なら、最初の負の数より右か、最後の負の数より左を取る。どちらも「区間の先頭から」か「末尾から」の積なので、左右から掛けていけば候補を全部通る（0 の後は 1 から始め直す）。

```py
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        best = nums[0]
        left = right = 1
        n = len(nums)
        for i in range(n):
            left = (left or 1) * nums[i]
            right = (right or 1) * nums[n - 1 - i]
            best = max(best, left, right)
        return best
```

性質（先頭か末尾から）は負の数の偶奇に依存するので、転用先は 1567 くらい。持っておくのは「片方向だと取りこぼすなら、逆方向からも走る」という考え方だけ（[[leetcode/product-of-array-except-self/main|Product of Array Except Self]]、[[leetcode/trapping-rain-water/main|Trapping Rain Water]]、Longest Valid Parentheses）。

### 解法3: 0 で区切って prefix の比（自分の方法を直したもの）— 覚えない

区間 `[i, j]` の積は `P(j) / P(i−1)`。最大にするには、`P(j)` と符号が同じで絶対値が一番小さい prefix で割る。0 が無い区間では `|P|` は単調に増えるので、正・負それぞれ一番早く現れたものが残る。

```py
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        def split_by_zero(nums):
            segments = []
            current = []
            for num in nums:
                if num == 0:
                    if current:
                        segments.append(current)
                    current = []
                else:
                    current.append(num)
            if current:
                # 残りも処理する
                segments.append(current)
            return segments

        def max_product_of(segment):
            # segment には 0 が含まれない
            min_positive_prefix = 1  # 空の prefix（左端が区間の先頭）
            max_negative_prefix = None  # まだ負の prefix が無い
            best = float('-inf')
            prefix = 1
            for num in segment:
                prefix *= num
                if prefix > 0:
                    best = max(best, prefix // min_positive_prefix)
                    min_positive_prefix = min(min_positive_prefix, prefix)
                else:
                    if max_negative_prefix is None:
                        best = max(best, prefix)
                        max_negative_prefix = prefix
                    else:
                        best = max(best, prefix // max_negative_prefix)
                        max_negative_prefix = max(max_negative_prefix, prefix)

            return best

        best = 0 if 0 in nums else float('-inf')
        for segment in split_by_zero(nums):
            best = max(best, max_product_of(segment))

        return best
```

覚えない理由

- 境界の処理が多い（区切り、正負2つの初期値、「まだ無い」状態、0 を候補に入れる）。Kadane ではすべて「`num` 単独を候補に入れる」1つに吸収される
- prefix の積がとても大きな数になる。Python では遅く、Java や C++ では桁あふれで壊れる
- 骨組みは部分配列パターンの「累積和 + HashMap」そのもので、型としてはすでに持っている

### 類題

- 同じ Kadane: [[leetcode/maximum-subarray/main|Maximum Subarray]]、[[leetcode/best-time-to-buy-and-sell-stock/main|Best Time to Buy and Sell Stock]]
- 代表2つの状態を持つ: [[leetcode/house-robber/main|House Robber]]
- prefix 型（差で作る）: [[leetcode/subarray-sum-equals-k/main|Subarray Sum Equals K]]
- 未着手: 918 Maximum Sum Circular Subarray（最大と最小を持つ）、1567 Maximum Length of Subarray With Positive Product

## Step3
