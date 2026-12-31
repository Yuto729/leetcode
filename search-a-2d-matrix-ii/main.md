---
tags:
  - leetcode
date: 2026-10-23
url: https://leetcode.com/problems/search-a-2d-matrix-ii/
difficulty: Medium
---

# 240. Search a 2D Matrix II

Write an efficient algorithm that searches for a value `target` in an `m x n` integer matrix `matrix`. This matrix has the following properties:

- Integers in each row are sorted in ascending from left to right.

- Integers in each column are sorted in ascending from top to bottom.

Example 1:
![](https://assets.leetcode.com/uploads/2020/11/24/searchgrid2.jpg)

Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 5
Output: true

Example 2:
![](https://assets.leetcode.com/uploads/2020/11/24/searchgrid.jpg)

Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 20
Output: false

## Step1

```
matrix = [
  [ 1,  4,  7, 11, 15],
  [ 2,  5,  8, 12, 19],
  [ 3,  6,  9, 16, 22],
  [10, 13, 14, 17, 24],
  [18, 21, 23, 26, 30],
]
target = 5   → true
target = 20  → false
```

matrix -> row_1, row2, ....
row_i[0] <= row_j[0]

first detect which row will contain target node by doing binary search on each row's top value

example above
topvalue = 1,2,3,10,18
target = 5 -> row 0,1,2(0-indexed) may contain 5

target = 20
in the worst case -> O(mlogn) martrix = m x n

also, make the list of last values of selected rows
last values in row 0,1,2
find index which has the first element that is more than or equals to target in [15,19,22]

```py
class Solution:
    def searchMatrix(self, matrix: List[List[int]], target: int) -> bool:
        top_values = [row[0] for row in matrix]
        last_candidate_row = bisect_right(top_values, target) - 1
        if last_candidate_row < 0:
            return False

        last_values = [matrix[i][-1] for i in range(len(matrix)) if i <= last_candidate_row]
        first_candidate_row = bisect_left(last_values, target)
        for i in range(first_candidate_row, last_candidate_row + 1):
            row = matrix[i]
            j = bisect_left(row, target)
            if row[j] == target:
                return True

        return False
```

```
matrix = [
  [ 1,  4,  7, 11, 15],
  [ 2,  5,  8, 12, 19],
  [ 3,  6,  9, 16, 22],
  [10, 13, 14, 17, 24],
  [18, 21, 23, 26, 30],
]
target = 5
last_candidate_row = 2
first_candidate_row = 0

return True

target = 20
last_candidate_row = 4
first_candidate_row -> bisect left in [15,19,22...]
= 2

```

test cases

- [1,2,3,4,5]
  taget 3

- [1,2,3,4,5]^T

### 最適化する

O(m + n)の解法がある。行列ということはグラフのような考え方ができそう

```
matrix = [
  [ 1,  4,  7, 11, 15],
  [ 2,  5,  8, 12, 19],
  [ 3,  6,  9, 16, 22],
  [10, 13, 14, 17, 24],
  [18, 21, 23, 26, 30],
```

1回の比較で行か列のどちらかを一つ捨てるので、行はm本、列はn本ということで最大O(m + n)

**右上から始める理由**

- 左上から始めると2方向とも大きく方向
- 右下も同様
- 左下から始めても解ける

```py
class Solution:
    def searchMatrix(self, matrix: List[List[int]], target: int) -> bool:
        m, n = len(matrix), len(matrix[0])
        row = 0
        col = n - 1
        row_diff = 1
        col_diff = 0
        while 0 <= row < m and 0 <= col < n:
            if col_diff == -1:
                if matrix[row][col] <= target:
                    row_diff = 1
                    col_diff = 0
            else:
                if matrix[row][col] >= target:
                    row_diff = 0
                    col_diff = -1
            if matrix[row][col] == target:
                return True
            row += row_diff
            col += col_diff

        return False
```

１ステップごとに列か行を選ぶということなので、row_diff, col_diffなしで書ける

```py
class Solution:
    def searchMatrix(self, matrix: List[List[int]], target: int) -> bool:
        m, n = len(matrix), len(matrix[0])
        row, col = 0, n - 1
        while 0 <= row < m and 0 <= col < n:
            value = matrix[row][col]
            if value == target:
                return True

            if value > target:
                col -= 1 # この列の下は全部 value 以上なので捨てる
            else:
                row += 1 # この行の左は全部value以下なので捨てる

        return False
```

**不変条件**: target が行列の中にあるなら、`matrix[row..m-1][0..col]` の長方形の中にある（未探索領域はいつも長方形）

- 初めに成り立つ: `row = 0, col = n - 1` なので長方形は行列全体
- 保たれる: `value > target` なら列 `col` の `row` から下は全部 `value` 以上なので、列を捨てても target は残りの中。`value < target` なら行 `row` の `col` から左は全部 `value` 以下なので、行を捨てても同じ
- 使える: 長方形が空（`row == m` または `col < 0`）になったら、target はどこにも無いので False

### 過去に解いた類題

- [[leetcode/spiral-matrix/main|Spiral Matrix]]
- [[leetcode/container-with-most-water/main|Container With Most Water]]
- [[leetcode/3sum/main|3Sum]]
- [[leetcode/find-k-pairs-with-smallest-sums/main|Find K Pairs with Smallest Sums]]
- [[leetcode/search-insert-position/main|Search Insert Position]]
- [[leetcode/valid-palindrome/main|Valid Palindrome]]

## Step2

## Step3
