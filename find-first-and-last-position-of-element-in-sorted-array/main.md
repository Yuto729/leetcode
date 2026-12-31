---
tags:
  - leetcode
date: 2026-10-25
url: https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/
difficulty: Medium
---

# 34. Find First and Last Position of Element in Sorted Array

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value.

If `target` is not found in the array, return `[-1, -1]`.

You must write an algorithm with `O(log n)` runtime complexity.

Example 1:
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
Example 2:
Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]
Example 3:
Input: nums = [], target = 0
Output: [-1,-1]

## まとめ（後で読む用）

- 位置づけ: 二分探索の lower bound / upper bound（[[leetcode/notes/二分探索|二分探索]]）。`first = bisect_left`、`last = bisect_right - 1`
- 見つからない判定は `first == len(nums) or nums[first] != target` の1か所だけでよい。これが通れば last は必ず正しい
- 学び
  - テストケースに「存在しない」を位置ごとに入れる（全部より小さい・値と値の間・全部より大きい）。「値と値の間」が抜けて、解法の段階の判定の誤りに気づけなかった
  - トレースで `nums[i]` の `i` が `len` になりうるかを確かめる。IndexError をトレースで自分で見つけた
  - 正しさの理由は、使う性質（ソート済み）を名前で出して1段ずつ言う

## Step1（初見の思考過程）

45分の模擬面接の形式で解いた（ヒントなし、42分）。

### 1. 確認

- ソート済みなので、target は連続して並ぶ（間に別の値が入らない）か → Yes。これが両端を二分探索で探せる前提
- 配列は空もありうる。長さは最大 10^5。値は -10^9〜10^9

### 2. 方針

- `bisect_left` で target 以上が最初に現れる位置 = first
- `bisect_right` で target より大きいものが最初に現れる位置。その1つ前 = last
- 時間 O(log n)、空間 O(1)
- 最初に言った判定「first と last が `[0, len)` に入っているか確かめてから返す」は誤り。`[5,7,7,8,8,10]`, target=6 だと first=1, last=0 で両方範囲内なので `[1, 0]` を返してしまう（コードでは `nums[first] != target` に変えたので結果は正しかった）

### 3. テストケース

```
[] target=0          -> [-1,-1]
[2] target=2         -> [0,0]
[1,2] target=2       -> [1,1]
[1,1] target=1       -> [0,1]
[1,2,2,3] target=2   -> [1,2]
[1] target=2         -> [-1,-1]
[-1,0,1] target=0    -> [1,1]
[-2,-1] target=-1    -> [1,1]
```

抜けていたもの: `[1,3] target=2`（値と値の間で存在しない）、`[2] target=1`（全部より小さい）

### 4. 最初のコード（判定の部分）

```py
first_index = bisect_left(nums, target)
if nums[first_index] != target:
    return [-1, -1]

# if nums[first_index] == target, last_index >= 0
last_index = bisect_right(nums, target) - 1
return [first_index, last_index]
```

トレースで `[1] target=2` を追ったところ、`first_index = 1` で `nums[1]` が範囲外（IndexError）になると気づいた。`first_index >= len(nums)` の確認を足した。

### 5. 最終のコード

```py
class Solution:
    def searchRange(self, nums: list[int], target: int) -> list[int]:
        if not nums:
            return [-1, -1]

        def bisect_left(nums, target):
            left = 0
            right = len(nums)
            while left < right:
                # nums[left: right] not searched yet
                # nums[:left] < target and nums[right:] >= target
                # so if left == right nums[left] is the first index where element that is more than or equal to target appears
                mid = (left + right) // 2
                if nums[mid] < target:
                    left = mid + 1
                else:
                    right = mid

            return left

        def bisect_right(nums, target):
            left = 0
            right = len(nums)
            while left < right:
                # nums[left: right] not searched yet
                # nums[:left] <= target and nums[right:] > target
                # so if left == right nums[left] is the first index where element that is more than target appears
                mid = (left + right) // 2
                if nums[mid] <= target:
                    left = mid + 1
                else:
                    right = mid

            return left

        first_index = bisect_left(nums, target)
        if first_index >= len(nums) or nums[first_index] != target:
            return [-1, -1]

        # if first_index < len(nums) and nums[first_index] == target, 0 <= last_index <= len(nums) - 1
        last_index = bisect_right(nums, target) - 1
        return [first_index, last_index]
```

トレース

```
- [] target=0
  if not nums -> return -1,-1

- [2] target=2
  bisect_left([2], 2)
  left=0,right=1
  nums[mid] == nums[0] >= 2
  left=0,right=0
  return 0
  bisect_right
  left=0,right=1
  nums[mid] <= 2
  left=1,right=1
  return 1
  return [0,0]

- [1,2,2,3] target=2
  first= 1
  last = 2
  return [1,2]

- [1] target=2
  first_index = 1
  nums[1] -> index error, so modify if statement
  return [-1,-1]
```

面接官に頼まれて追った例2（存在しない、値と値の間）

```
nums = [5, 7, 7, 8, 8, 10] target=6
bisect_left(nums, 6)
left right | mid | nums[mid]<6 | 代入
0 6 | 3 | 8<6 F | right=3
0 3 | 1 | 7<6 F | right=1
0 1 | 0 | 5<6 T | left=1
1 1 | left<right F -> return 1
nums[1]=7 != 6 -> return [-1,-1]
```

`if not nums` は、後の `first_index >= len(nums)` が空配列も扱うので無くても動く。

## Step2（フォローアップで聞かれたこと）

### last が正しい理由

最初の答えは「first で target があると分かっているので、last も target」。骨組みは正しいが、ソート済みであることを使う1段が抜けていた。

```
r = bisect_right(nums, target)
1. nums[r-1] <= target                 （bisect_right の定義）
2. nums[first] == target で first < r   （first は target 以下の範囲にある）
3. ソート済みなので nums[r-1] >= nums[first] = target   ← ここが抜けていた
4. 1 と 3 から nums[r-1] == target
```

ソートされていない `[2, 1]` target=2 では、1 と 2 が成り立つのに `nums[1]=1` で target ではない。だから 3 が要る。

### 何回ループするか（n = 10^5、全部 target）

- 答えは「log(10^5) ≈ 15」。正しくは `2^10 ≈ 10^3` より `10^5 ≈ 2^17`。1回の探索で約17回、2回で約34回
- 線形に走査すると最悪 10^5 回
- 2^10 = 10^3を覚えておく

### Java で `mid = (left + right) / 2` は安全か

- 長さ 10^5 なら安全（答えでは `10^5 ≈ 2^15` と言ったが、正しくは約 2^17。どちらでも int に収まる）
- 長さが 2^31 − 1 近くまでありうるとき、`left` は 0 のままとは限らない。target が末尾近くにあると `left` も `right` も 2^31 に近づき、`left + right` が int を超える
- 直し方は `mid = left + (right - left) / 2`。Python の int は上限が無いので起きない
- 前にも扱った: [[leetcode/first-bad-version/main#補足: オーバーフローについて|First Bad Version の補足]]（同じ `mid` の書き方）。二分探索以外の int のオーバーフローは [[leetcode/string-to-integer-atoi/main|String to Integer (atoi)]]（`2^31` を一瞬でも作ると溢れる）、[[leetcode/palindrome-number/main|Palindrome Number]]（反転した数が溢れる）

### 実務ではどこで使うか

時刻順に並んだログから範囲を取り出す、データベースのインデックスを使った範囲検索（`WHERE t BETWEEN a AND b`）。範囲の両端を二分探索で見つけ、間を読む。O(log n + k)

### 類題

- 同じ lower bound: [[leetcode/search-insert-position/main|Search Insert Position]]、[[leetcode/first-bad-version/main|First Bad Version]]
- 答えへの二分探索: [[leetcode/koko-eating-bananas/main|Koko Eating Bananas]]
- ソートが崩れた配列の二分探索: [[leetcode/search-in-rotated-sorted-array/main|Search in Rotated Sorted Array]]

## Step3
