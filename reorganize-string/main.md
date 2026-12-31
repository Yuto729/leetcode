---
tags:
  - leetcode
date: 2026-10-23
url: https://leetcode.com/problems/reorganize-string/
difficulty: Medium
---

# 767. Reorganize String

Given a string `s`, rearrange the characters of `s` so that any two adjacent characters are not the same.

Return any possible rearrangement of `s` or return `""` if not possible.

Example 1:
Input: s = "aab"
Output: "aba"
Example 2:
Input: s = "aaab"
Output: ""

## Step1

1. 例をいくつか試し、できない例を見つける
   aab -> aba ok
   aaab -> not ok
   aabb -> abab ok
   aaabb -> ababa ok

2. なぜできないのか？

他に作れないもの
aaaabb -> not ok
aが多すぎてできない。aがいくつ以上あるとできない？
-> 長さ4ならそのうち3つ, 長さ6ならそのうち4つ（3つまでならできる）

つまり一番多い文字が過半数あると条件を満たす文字列の並び替えは存在しない
ある文字cがf個あるとき、cが隣りあわないようにするには、他の文字で間f-1個を埋める必要がある。このとき他の文字がf-1個未満しかない、つまり(n - f) < f-1

=> (n+1)/2 < fのときその文字が隣り合ってしまう。このような文字が少なくとも一つ存在するとき = 一番頻度の高い文字について上記の条件が成立してしまうとき、作れない

逆に一番多い文字が f <= (n + 1) / 2を満たせば他の文字も満たすので作ることができる。

3. ギリギリの場合でも作れる置き方を考える

- 一番多い文字をまずなんとかしたい。最初になるべく離して置くようにする
  - 一つおきに置けば一旦大丈夫そう

- aaabbなら a a aとまずは置く。以下のようなギリギリ作れる例で考えてみるとaが必ず偶数番目にある
  - ababa
  - abaca

- 残りは空いた場所に埋める
- 「挿入」じゃなくて「場所を決めて埋める」と考える方が楽になる。

4. 本当に上記の方法でできるか？

「同じ文字が隣り合うとしたらどこで起きるか」 -> 起きうるのは、偶数番目から奇数番目へ折り返すところ。偶数番目を全部埋めた上で、折り返すところで隣り合うことが発生するのは、その文字がceil(n/2)個以上必要である。これが可能なのは一番多い文字だけで最初に置いてある上、満たさないものは最初に弾いているので問題ないことがわかる

個数が過半数かどうかを判定に使っている問題を前に解いたことがある
[[leetcode/majority-element/main|Majority Element]]

O(n)

```py
class Solution:
    def reorganizeString(self, s: str) -> str:
        n = len(s)
        char_to_freq = Counter(s)
        sorted_chars_by_freq = sorted(char_to_freq, key=lambda x: char_to_freq[x], reverse=True)
        most_freq_char = sorted_chars_by_freq[0]
        if char_to_freq[most_freq_char] > (n + 1) // 2:
            return ""

        result = [""] * n
        index = 0
        for c in sorted_chars_by_freq:
            freq = char_to_freq[c]
            for _ in range(freq):
                if index >= n:
                    index = 1
                result[index] = c
                index += 2

        return "".join(result)
```

こっちは、最初に一番多い文字の分だけバケットを作成し、順番にそれ以外の文字をバケットに入れていく

```py
class Solution:
    def reorganizeString(self, s: str) -> str:
        n = len(s)
        char_to_freq = Counter(s)
        sorted_chars_by_freq = sorted(char_to_freq, key=lambda x: char_to_freq[x], reverse=True)
        most_freq_char = sorted_chars_by_freq[0]
        if char_to_freq[most_freq_char] > (n + 1) // 2:
            return ""

        chunk_list = [[most_freq_char] for _ in range(char_to_freq[most_freq_char])]
        index = 0
        for c in sorted_chars_by_freq[1:]:
            freq = char_to_freq[c]
            for _ in range(freq):
                if index >= len(chunk_list):
                    index = 0
                chunk_list[index].append(c)
                index += 1

        result = []
        for chunk in chunk_list:
            result.append("".join(chunk))

        # return "".join("".join(chunk) for chunk in chunk_list)でもできる

        return "".join(result)
```

一番思いつきやすいのはヒープによる貪欲法

- 左から一文字ずつ置いていく。直前の文字とは違う文字を選ぶ
  - どの文字を選んだらいいか？ -> 残りが一番多い文字を先に置いていく。多い文字を後回しにすると最後にその文字だけ残ってしまうから。
  - 残りが一番多い文字を取り出すために、ヒープを使う。計算量はO(nlogk)

-> 一番多いものから順に入れていくという問題は前に解いたことがある
- [[job_hunting/Amazon/Amazonオンラインアセスメント復習|Amazon の OA の問題]]。各文字に枠を配る問題で、「いま最大（ボトルネック）の文字に1枠ずつ足す」をヒープで繰り返すと最大値が最小になる貪欲（議席配分と同じ構造）

### 過去に解いた類題

- [[leetcode/majority-element/main|Majority Element]]
- [[leetcode/top-k-frequent-elements/main|Top K Frequent Elements]]
- [[leetcode/longest-palindrome/main|Longest Palindrome]]
- [[leetcode/meeting-rooms-ii/main|Meeting Rooms II]]
- [[leetcode/find-k-pairs-with-smallest-sums/main|Find K Pairs with Smallest Sums]]

## Step2

## Step3
