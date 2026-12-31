---
tags:
  - leetcode
date: 2026-10-16
url: https://leetcode.com/problems/koko-eating-bananas/
difficulty: Medium
---

# 875. Koko Eating Bananas

Koko loves to eat bananas. There are `n` piles of bananas, the `i^th` pile has `piles[i]` bananas. The guards have gone and will come back in `h` hours.

Koko can decide her bananas-per-hour eating speed of `k`. Each hour, she chooses some pile of bananas and eats `k` bananas from that pile. If the pile has less than `k` bananas, she eats all of them instead and will not eat any more bananas during this hour.

Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.

Return the minimum integer `k` such that she can eat all the bananas within `h` hours.

Example 1:
Input: piles = [3,6,7,11], h = 8
Output: 4

Example 2:
Input: piles = [30,11,23,4,20], h = 5
Output: 30

Example 3:
Input: piles = [30,11,23,4,20], h = 6
Output: 23

## Step1

```py
class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:
        left_k = 1
        right_k = max(piles)
        def can_consume_piles_within_h(k):
            def ceil(p, k):
                return p // k if p % k == 0 else p // k + 1

            hour = 0
            for pile in piles:
                hour += ceil(pile, k)

            return hour <= h

        while left_k < right_k:
            mid_k = (left_k + right_k) // 2
            if not can_consume_piles_within_h(mid_k):
                left_k = mid_k + 1
            else:
                right_k = mid_k

        return left_k
```

test

let me trace by using table to track each variables

- [3, 6, 7, 11], h = 8

```
left right mid hour T/F -> 表の列はちゃんと変数名にする
   1  11    6   6    T
   1  6     3   10   F
   4  6     5   8    T
   4  5     4   8    T
   4  4     4   8    T -> この行は実行されないので書かない。行を足す前にループの条件を読む
end loop
return 4
```

- [4], h = 3

```
left right mid hour T/F
   1  4    2   2    T
   1  2    1   4    F
   2  2    2   2    T
end loop
return 2
```

### 模範的なトレースのやり方

上からコードを見て、

- 条件
- mid
- 判定
- 遷移
  を書いていくと良い

```
while left_k < right_k | mid_k | hour | evaluation
1 < 11 | 6 | 6 | T
1 < 6 | 3 | 10 | F
4 < 6 | 5 | 8 | T
4 < 5  | 4 | 8 | T
not 4 < 4
return 4

```

## Step2

## Step3

```

```