---
tags:
  - leetcode
date: 2026-10-24
url: https://leetcode.com/problems/fruit-into-baskets/
difficulty: Medium
---

# 904. Fruit Into Baskets

You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array `fruits` where `fruits[i]` is the type of fruit the `i^th` tree produces.

You want to collect as much fruit as possible. However, the owner has some strict rules that you must follow:

- You only have two baskets, and each basket can only hold a single type of fruit. There is no limit on the amount of fruit each basket can hold.

- Starting from any tree of your choice, you must pick exactly one fruit from every tree (including the start tree) while moving to the right. The picked fruits must fit in one of your baskets.

- Once you reach a tree with fruit that cannot fit in your baskets, you must stop.

Given the integer array `fruits`, return the maximum number of fruits you can pick.

Example 1:
Input: fruits = [1,2,1]
Output: 3
Explanation: We can pick from all 3 trees.

Example 2:
Input: fruits = [0,1,2,2]
Output: 3
Explanation: We can pick from trees [1,2,2].
If we had started at the first tree, we would only pick from trees [0,1].

Example 3:
Input: fruits = [1,2,3,2,2]
Output: 4
Explanation: We can pick from trees [2,3,2,2].
If we had started at the first tree, we would only pick from trees [1,2].

## Step1

典型的な尺取り法
要するに、「二種類以下の数字で構成されるという条件のもとで部分配列の中で最大の長さ」を求めれば良い

[1,2,3,2,2]だったら、

1から始めると、1 -> 2で二種類になってしまうので2つ
2から始めると 2 -> 3 -> 2 -> 2 で4つ

[1,1,1,1,1]
1 -> 1 -> ... -> 1
一種類なので一つのバスケットに全て入る

部分配列の長さの最大値はスライディングウィンドウ（尺取り）が検討できる。尺取りが使える条件は、条件が単調であること。
この場合は、ある部分配列が条件を満たすときその部分配列も条件を満たすので単調である。
右を進めれば進めるほど条件を満たさなくなっていき、左を削れば条件を満たす

```py
class Solution:
    def totalFruit(self, fruits: list[int]) -> int:
        fruit_to_freq = defaultdict(int)
        num_fruit_kind = 0
        left = 0
        max_total_fruits = 0
        for right in range(len(fruits)):
            # fruits[left: right]は条件を満たす
            # left < right
            if fruit_to_freq[fruits[right]] == 0:
                num_fruit_kind += 1
            fruit_to_freq[fruits[right]] += 1
            while left < right and num_fruit_kind > 2:
                fruit_to_freq[fruits[left]] -= 1
                if fruit_to_freq[fruits[left]] == 0:
                    num_fruit_kind -= 1
                left += 1
            # fruits[left: right + 1]は条件を満たす
            max_total_fruits = max(max_total_fruits, right - left + 1)

        return max_total_fruits
```

fruits = [1,2,3,2,2]

```
left  right  fruit_to_freq  num_fruit_kind  left   max
init
  0     NA        {}          0             0
_____________________________________________
loop
  0     0        1:1         1              1
  0     1        2:1         2              2
  0     2        3:1 1:0     3 -> 2  0 -> 1  2
  1     3        2:2         2              3
  1     4        2:3         2              4
```

### 類題

- パターン: [[leetcode/notes/部分配列系問題のパターン|部分配列系問題のパターン]]（条件を満たす最短・最長で、条件が単調 → 尺取り）
- 同じ尺取り: [[leetcode/longest_substring_without_repeating_characters/main|Longest Substring Without Repeating Characters]], [[leetcode/minimum-window-substrin/main|Minimum Window Substring]], [[leetcode/minimum-size-subarray-sum/main|Minimum Size Subarray Sum]]

## Step2

## Step3
