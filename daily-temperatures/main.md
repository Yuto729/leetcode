---
tags:
  - leetcode
date: 2026-10-26
url: https://leetcode.com/problems/daily-temperatures/
difficulty: Medium
---

# 739. Daily Temperatures

Given an array of integers `temperatures` represents the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the `i^th` day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] == 0` instead.

Example 1:
Input: temperatures = [73,74,75,71,69,72,76,73]
Output: [1,1,4,2,1,1,0,0]
Example 2:
Input: temperatures = [30,40,50,60]
Output: [1,1,1,0]
Example 3:
Input: temperatures = [30,60,90]
Output: [1,1,0]

## まとめ（後で読む用）

- 位置づけ: 単調スタックのいちばん素直な形（Next Greater Element）。一覧は [[leetcode/notes/単調スタック|単調スタック]]
- stack を「より暖かい日を待っている日」と読む。新しい日が来たら、それで答えが決まる日を上から pop する
- 単調になる理由は覚えなくても導ける: 古い待ちの日より暖かい日が後から来たら、その時点で古い日は pop されているはず。だから気温は下から上へ増えない
- 比較は `<`（同じ気温は「暖かい」ではない）。stack には気温ではなく index を積む（日数の差が要る）
- 時間 O(n): 各 index は push 1回、pop 高々1回。空間 O(n): 気温が下がり続けると全部残る

## Step1

解説（素直な解法 O(n^2) → 「待っている日」を stack に溜める）を読んでから、自分で書いた。

```py
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        # define stack as "answer is not decided yet"
        # Everyday, pop days before yesterday from stack which is less than today and insert the gap into answer
        # temperatures of days in stack is non increasing because if there are days which are increasing, the old day's answer must be done by new day

        stack = [] # 待っている日
        result = [0] * len(temperatures)
        for day, temp in enumerate(temperatures):
            # 答えが決まる日を抽出する
            while stack and temperatures[stack[-1]] < temp:
                i = stack.pop() # dayにつき一回 -> 合計n回
                result[i] = day - i
            
            # stack[-1] >= temp
            stack.append(day) # dayにつき一回
        
        return result
```

`# stack[-1] >= temp` は index と気温を比べた書き方になっている。正しくは「stack が空か、`temperatures[stack[-1]] >= temp`」（空になって抜けることもある）

トレース

```
temperatures = [73,74,75,71,69,72,76,73]
stack = []
day  temp pop stack result
 0    73   na  [0] [0,0,0,0,0,0,0,0]
 1    74   0   [1] [1,0,0,0,0,0,0,0]
 2    75   1   [2] [1,1,0,0,0,0,0,0]
 3    71   na  [2,3] [1,1,0,0,0,0,0,0]
 4    69  na   [2,3,4] [1,1,0,0,0,0,0,0]
 5    72  4,3   [2,5]   [1,1,0,2,1,0,0,0]
 6    76  5,2   [6]  [1,1,4,2,1,1,0,0]
 7    73  na    [6,7] [1,1,4,2,1,1,0,0]
 return
```

テストケースに足すなら `[70,70] -> [0,0]`（同じ気温。`<=` にすると誤る）

### 関連問題

- 同じ単調スタック: [[leetcode/largest-rectangle-in-histogram/main|Largest Rectangle in Histogram]], [[leetcode/sum-of-subarray-minimums/main|Sum of Subarray Minimums]], [[leetcode/trapping-rain-water/main|Trapping Rain Water]]
- 不変条件の考え方: [[leetcode/notes/不変条件と境界条件の設計#パターンE：単調スタック／補助構造|不変条件と境界条件の設計（パターンE）]]

## Step2

### 右から走査して `stack[-1]` を読む版

「次に暖かい日」を、pop した日に書くのではなく、pop し終えた後の top から読む。右から走査すると、進む向きの先にあった答えが「来た向き」になるので読める。

- stack は「`i` より右にある、まだ答えになりうる候補の日」。気温は上（近い日）へ行くほど狭義に下がる
- 自分より近くに、自分以上に暖かい日が来たら、その日はもう誰の答えにもならないので捨てる（pop 条件 `<=`。同じ気温は答えにならない）

```py
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        n = len(temperatures)
        result = [0] * n
        stack = []  # i より右の候補の日。気温は上へ行くほど狭義に下がる
        for i in range(n - 1, -1, -1):
            while stack and temperatures[stack[-1]] <= temperatures[i]:
                stack.pop()
            result[i] = stack[-1] - i if stack else 0
            stack.append(i)
        return result
```

左から版とは pop 条件の等号が逆になる（左から: `<` で pop、右から: `<=` で pop）。どちらも「同じ気温は答えにならない」から決まる。左から版と結果が一致することを確認済み。違いの整理は [[leetcode/notes/単調スタック#pop した要素を拾うか、pop した後の top を読むか|単調スタック]]

## Step3
