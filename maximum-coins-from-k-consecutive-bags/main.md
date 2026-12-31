---
tags:
  - leetcode
date: 2026-10-16
url: https://leetcode.com/problems/maximum-coins-from-k-consecutive-bags/
difficulty: Medium
---

# 3413. Maximum Coins From K Consecutive Bags

There are an infinite amount of bags on a number line, one bag for each coordinate. Some of these bags contain coins.

You are given a 2D array `coins`, where `coins[i] = [li, ri, ci]` denotes that every bag from `li` to `ri` contains `ci` coins.

The segments that `coins` contain are non-overlapping.

You are also given an integer `k`.

Return the maximum amount of coins you can obtain by collecting `k` consecutive bags.

Example 1:
Input: coins = [[8,10,1],[1,3,2],[5,6,4]], k = 4

Output: 10

Explanation:

Selecting bags at positions `[3, 4, 5, 6]` gives the maximum number of coins: `2 + 0 + 4 + 4 = 10`.

Example 2:
Input: coins = [[1,10,3]], k = 2

Output: 6

Explanation:

Selecting bags at positions `[1, 2]` gives the maximum number of coins: `3 + 3 = 6`.

## Step1

- Positions: each position is at least 1 and at most 10^9.
- "Length of segments": that could mean two things, so here are both.
  - The number of segments is up to 10^5.
  - A single segment can span up to 10^9 positions, since l and r can each be anywhere from 1 to 10^9.
- k: it's between 1 and 10^9. It isn't tied to the segment lengths. k can be shorter than a segment, longer than a segment, or even longer than the distance from the first segment to the last one.

```
segments = [[1, 3, 2], [5, 6, 4]], k = 4

position: 1  2  3  4  5  6
coins:    2  2  2  0  4  4
```

最初にsegment[0]でソートする。
[1,3,2] 2 2 2
4 0
[5,6,4] 4 4

1. segmentsをsortする
2. segmentを一つずつ見ていく。左端が決まると右端も決まる。右に動かしたときの増減は以下のように分類できる

- 窓の端がどちらもセグメントの端に一致しない間、一定の値で増加するか減少するかの二択である
- 窓の左がセグメントの始まりかつ窓の右がセグメントの始まりのときも同様に右に動かすと、一定の増減になる
- 窓の左がセグメントの終わりかつ右がセグメントの始まりのとき、一定の増加になる
- 窓の左がセグメントの始まりかつ右がセグメントの終わりのとき、新しいセグメントに切り替わるのでわからない
- 窓の左が終わりかつ右も終わりのとき、これもわからない

よって、windowの左端があるセグメント（ルートセグメントとする）に含まれるときの局所的な最大値を求めるとき、

1. 右端が含まれうるセグメント一覧を求める（セグメント1 ~ セグメントkとする）
2. 各セグメント（jとする）について局所的な最大値を計算する
   - セグメントjの値 > ルートセグメントの値: windowの右端がセグメントjの右端に来るときが最大値
     - よく考えたらセグメントjの右端に来ることが可能かどうかがまずわからないな
   - セグメントjの値 <= ルートセグメントの値: windowの左端がルートセグメントに来るときが最大

上記は要するにwindowの両端がセグメントの端じゃないときは、増えるか減るかなので、windowの左端がセグメントの左端に来るか、windowの右端がセグメントの右端に来るかが最大になるときで、
合計の増え方が変わるのは窓の端が区間の端を超える瞬間だけだが、その場合もwindowの端がセグメントの端に一致するときだけ考えれば良いことになる

問題は窓[l_i, l_i + k - 1]の合計をの合計を速く求めること
i + k - 1が属するセグメントのインデックスは二分探索で高速に求められる。これを求めたら総和を計算するのはできる

解法をわかりやすく解説したもの
https://claude.ai/artifact/QHC9GpcXkvkJiDw2yvWf6K

以下の解法は難しく、ミスも多くなる。別解の方で覚えた方がいい

```py
class Solution:
    def maximumCoins(self, coins: List[List[int]], k: int) -> int:
        sorted_coins = sorted(coins, key=lambda x: x[0])
        # windowの端が境界にある時
        # w_left = l, w_right = rとなる
        # w_left = lのときの窓内の合計 = lからl + kが属するbagの手前のbagまでの総和 + l+kが属するbagの始まりからl + kまでの和

        # windowの和 -> prefix sumがすぐに思いつく
        # prefix sumは先頭に必ず0を置く
        # [0, bag 0の和, bag 1までの和, bag2までの和....]
        # bag i ~ bag jまでの和 = prefix[j + 1] - prefix[i]

        def calculate_max_coins_left_aligned(coins, k):
            sorted_coins = sorted(coins, key=lambda x: x[0])
            prefix_sum = [0]
            for l, r, c in sorted_coins:
                prefix_sum.append(prefix_sum[-1] + (r - l + 1) * c)

            max_sum = 0
            for left_bag, (l, r, c) in enumerate(sorted_coins):
                window_left = l
                window_right = window_left + k - 1
                right_bag = bisect_right(sorted_coins, window_right, key=lambda x: x[0]) - 1
                sum_of_window = prefix_sum[right_bag] - prefix_sum[left_bag] + (min(window_right, sorted_coins[right_bag][1]) - sorted_coins[right_bag][0] + 1) * sorted_coins[right_bag][2]
                max_sum = max(max_sum, sum_of_window)

            return max_sum

        max_coins_left_aligned = calculate_max_coins_left_aligned(coins, k)
        max_coins_right_aligned = calculate_max_coins_left_aligned([[-r, -l, c] for l, r, c in coins], k)
        return max(max_coins_left_aligned, max_coins_right_aligned)
```

### スイープライン

```py
class Solution:
    def maximumCoins(self, coins: List[List[int]], k: int) -> int:
        events = defaultdict(int)
        # delta_sの差分のイベント
        # delta_s = f(s + k) - f(s)
        # s + k = l, r or s = l, rとなるsにマーカーを置く
        for l, r, c in coins:
            events[l - k] += c
            events[r + 1 - k] += -c
            events[l] += -c
            events[r + 1] += c

        xs = sorted(events)
        # delta_sの差分を累積してdelta_sを復元
        delta_s = [0]
        for x in xs:
            delta_s.append(delta_s[-1] + events[x])

        # delta_sを累積してsを復元
        max_sum = 0
        current_window_sum = 0
        for i in range(1, len(xs)):
            current_window_sum += delta_s[i] * (xs[i] - xs[i - 1])
            print(current_window_sum)
            max_sum = max(current_window_sum, max_sum)

        return max_sum


"""
k = 4
sは窓の左端
以下は窓のどちらかが区間の左か右端に一致するときのf(s+4)（窓の右端）, f(s)（窓の左端）自体の差分を調べる
         -3 -2 -1 0   1   3   4   5   6  7   8  10 11
f(s+4)   +2      -2  +4  -4   +1        -1
f(s)                 -2       +2  -4    +4  -1     +1
合計     +2      -2  +2  -4   +3  -4    +3  -1     +1
events
(-3, +2), (0, -2), (1, +2) (3, -4) (4, +3) (5, -4) (7, +3) (8, -1) (11, +1)

         -3  -2  -1  0  1  2  3   4  5  6  7  8  9  10  11
delta_s  2   2   2   0  2  2  -2  1  -3 -3 0  -1 -1 -1  0
    s    0   2   4   6  6  8  10  8  9  6  3  3  2  1   0


S(xs[i]) = S(xs[i-1]) + (xs[i] - xs[i-1]) * delta_s[i]
"""
```

### スイープの型（差分を取る回数ごと）

1回：求めたい量が階段状（区間ごとに一定）

```py
def sweep_once(intervals):
    events = defaultdict(int)             # 位置 → 値の変化
    for start, end in intervals:          # [start, end) の半開区間
        events[start] += 1
        events[end] -= 1

    value = best = 0
    for x in sorted(events):
        value += events[x]                # ① 値を変える
        best = max(best, value)           # ② 読む（x から次の点まで、この値が続く）
    return best
```

2回：求めたい量が折れ線（区間ごとに直線）

```py
def sweep_twice(events):                  # events: 位置 → 傾きの変化
    xs = sorted(events)
    value = slope = best = 0
    prev = xs[0]
    for x in xs:
        value += slope * (x - prev)       # ① 前の点から、いまの傾きで進む
        best = max(best, value)           # ② 読む
        slope += events[x]                # ③ 傾きを変える（ここから先に効く）
        prev = x
    return best
```

3回：求めたい量が区間ごとに2次式

```py
def sweep_three_times(events):            # events: 位置 → 傾きの傾きの変化
    xs = sorted(events)
    value = slope = curve = 0
    prev = xs[0]
    values = {}
    for x in xs:
        d = x - prev
        value += slope * d + curve * d * (d - 1) // 2   # ① 進む（傾きが1歩ごとに curve ずつ変わる）
        slope += curve * d
        values[x] = value                 # ② 読む（2次式なので最大は点の間にもありうる）
        curve += events[x]                # ③ 傾きの傾きを変える
        prev = x
    return values
```

| | 1回 | 2回 | 3回 |
|---|---|---|---|
| events に置くもの | 値の変化 | 傾きの変化 | 傾きの傾きの変化 |
| 持つ変数 | `value` | `value`, `slope` | `value`, `slope`, `curve` |
| ループの中 | 変える → 読む | 進める → 読む → 変える | 進める → 読む → 変える |

### 過去に解いた類題

- [[leetcode/meeting-rooms/main|Meeting Rooms]]
- [[leetcode/meeting-rooms-ii/main|Meeting Rooms II]]
- [[leetcode/merge-intervals/main|Merge Intervals]]
- [[leetcode/insert-interval/main|Insert Interval]]
- [[leetcode/maximum-profit-in-job-scheduling/main|Maximum Profit in Job Scheduling]]
- [[leetcode/subarray-sum-equals-k/main|Subarray Sum Equals K]]
- [[leetcode/minimum-size-subarray-sum/main|Minimum Size Subarray Sum]]
- [[leetcode/longest_substring_without_repeating_characters/main|Longest Substring Without Repeating Characters]]

## Step2

## Step3
