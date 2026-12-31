---
tags:
  - leetcode
date: 2026-10-24
url: https://leetcode.com/problems/edit-distance/
difficulty: Medium
---

# 72. Edit Distance

Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`.

You have the following three operations permitted on a word:

- Insert a character

- Delete a character

- Replace a character

Example 1:
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation:
horse -> rorse (replace 'h' with 'r')
rorse -> rose (remove 'r')
rose -> ros (remove 'e')

Example 2:
Input: word1 = "intention", word2 = "execution"
Output: 5
Explanation:
intention -> inention (remove 't')
inention -> enention (replace 'i' with 'e')
enention -> exention (replace 'n' with 'x')
exention -> exection (replace 'n' with 'c')
exection -> execution (insert 'u')

inten tion
execu tion

eat
sync
全部違うので大きいほうの文字数分操作が必要

eat
give
これも4回。共通するeに合わせると返って多くなる

大きいほうの文字の範囲内でずらして共通部分を作れるかどうか
k回の操作で一致させることができるか？を考える

例. horse -> ros

- 1回の操作
  文字数が違うので難しい
- 2回の操作
  horse -> ros
  いらない文字（変換先に一度も出てきていない文字）を削除 -> eを削除
  hors
  hをrに変換
  できない

- 3回の操作
  いらない文字を削除 eを削除
  h -> r
  rors
  いらない文字を削除（多い文字を一つ削除）

同じ順番で現れる共通の文字で揃え、残りの差分を数える
同じ順番で現れる共通の文字はDPで求めることができる

dp[i][j] = word1の先頭i文字をword2の先頭j文字に変える最小回数

1. word1[i−1] と word2[j−1]（それぞれの最後の文字）が同じとき

dp[i][j]はdp[i-1][j-1]と同じ

2. 違うとき

最後の一手は挿入、削除、置き換えのどれか

- dp[i-1][j-1]かつ置き換え
- dp[i-1][j]かつ削除
- dp[i][j-1]かつ挿入

これらのうちの最小をとる

## Step1

```
ij 0 1 2 3 4 5
0  x x x x x x
1  x
2  x
3  x
4  x
```

正解だけど、インデックスをめちゃめちゃ間違った。トレースはちゃんとやろう

```py
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        # dp[i][j]をword1[:i]までをword2[:j]までに変換するときに必要な最小の操作回数と定義する
        dp = [[0] * (len(word2) + 1) for _ in range(len(word1) + 1)]
        # 初期化
        # word1[:0] = "" をword2[:j]にしたい
        # word1[:i] = "" をword2[:0]にする
        for j in range(1, len(word2) + 1):
            dp[0][j] = j
        for i in range(1, len(word1) + 1):
            dp[i][0] = i

        # 状態遷移
        # word1[i - 1] == word2[j - 1]の場合
        # dp[i][j] = dp[i - 1][j - 1]
        # そうで無い場合
        # 最後の操作は挿入、削除、置き換えのどれか
        # dp[i][j] = min(dp[i-1][j-1], dp[i][j-1], dp[i-1][j]) + 1 それぞれ置き換え、挿入、削除に対応する
        for i in range(1, len(word1) + 1):
            for j in range(1, len(word2) + 1):
                if word1[i - 1] == word2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
                else:
                    dp[i][j] = min(dp[i - 1][j - 1], dp[i][j - 1], dp[i - 1][j]) + 1

        return dp[-1][-1]
```

トレース

Input: word1 = "horse", word2 = "ros"

```
ij "" r o s
"" 0  1 2 3
h  1  1 2 3
o  2  2 1 2
r  3  2 2 2
s  4  3 3 2
e  5  4 4 3
```

以下のように書くとインデックスを間違えにくくなる

```py
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        m, n = len(word1), len(word2)
        # dp[i][j]をword1[:i]までをword2[:j]までに変換するときに必要な最小の操作回数と定義する (i, jは文字数)
        dp = [[0] * (n + 1) for _ in range(m + 1)]
        # 初期化
        # word1[:0] = "" をword2[:j]にしたい
        # word1[:i] を word2[:0] = "" にする
        for j in range(1, n + 1):
            dp[0][j] = j # j文字を全部挿入
        for i in range(1, m + 1):
            dp[i][0] = i # i文字を全部削除

        # 状態遷移
        # word1[i - 1] == word2[j - 1]の場合
        # dp[i][j] = dp[i - 1][j - 1]
        # そうで無い場合
        # 最後の操作は挿入、削除、置き換えのどれか
        # dp[i][j] = min(dp[i-1][j-1], dp[i][j-1], dp[i-1][j]) + 1 それぞれ置き換え、挿入、削除に対応する
        for i in range(1, m + 1):
            for j in range(1, n + 1):
                last1, last2 = word1[i - 1], word2[j - 1] # -1はこの行だけ. i文字目, j文字目が等しい
                if last1 == last2:
                    dp[i][j] = dp[i - 1][j - 1]
                else:
                    replace = dp[i - 1][j - 1]
                    delete = dp[i - 1][j]
                    insert = dp[i][j - 1]
                    dp[i][j] = min(replace, delete, insert) + 1

        return dp[m][n]
```

### 過去に解いた類題

- 2つの文字列を比べる（`dp[i][j]` の入り口）: [[leetcode/is-subsequence/main|Is Subsequence]]
- 同じ表で、より簡単な版（まだ解いていない）: [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)
- 同じ形の表を左上から埋める DP: [[leetcode/unique-paths/main|Unique Paths]], [[leetcode/unique-paths-ii/main|Unique Paths II]]
- 文字列の `dp[i][j]`（区間）: [[leetcode/longest-palindromic-substring/main|Longest Palindromic Substring]]
- 文字列の接頭辞の DP: [[leetcode/word-break/main|Word Break]]
- パターン: [[leetcode/notes/文字列系問題のパターン|文字列系問題のパターン]]

## Step2

## Step3
