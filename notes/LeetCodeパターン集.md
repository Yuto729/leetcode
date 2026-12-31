---
tags:
  - leetcode
  - algorithm
---

# LeetCode パターン集

問題の種類に依存しない考え方をここに書く。問題の種類ごとの表は下のノートへ。

- [[leetcode/notes/部分配列系問題のパターン|部分配列系問題のパターン]]
- [[leetcode/notes/文字列系問題のパターン|文字列系問題のパターン]]
- [[leetcode/notes/二分探索|二分探索]]
- [[leetcode/notes/単調スタック|単調スタック]]
- [[leetcode/notes/ヒープ|ヒープ]]
- [[leetcode/notes/グラフ|グラフ]]
- [[leetcode/notes/再帰|再帰]]
- [[leetcode/notes/不変条件と境界条件の設計|不変条件と境界条件の設計]]

## 聞かれ方 → 最初に疑うもの

| 聞かれ方 | 最初に疑うもの | 例 |
|---|---|---|
| **何通り**あるか（数え上げ） | DP（貪欲では数えられない） | [[leetcode/paint-fence/main\|Paint Fence]], [[leetcode/unique-paths/main\|Unique Paths]], [[leetcode/climbing-stairs/main\|Climbing Stairs]] |
| 変換・到達の**最小の操作回数**で、操作が複数種類ある | DP（状態が順に並ぶとき）／BFS（状態が自由に行き来するとき） | [[leetcode/edit-distance/main\|Edit Distance]], [[leetcode/coin-change/main\|Coin Change]], [[leetcode/word-ladder/main\|Word Ladder]] |
| **可能か**、または条件を満たすものを**1つ作れ** | 貪欲・構成（作れる条件を先に式にする） | [[leetcode/reorganize-string/main\|Reorganize String]] |
| 条件を満たす**最小（最大）の値**、最大の最小化 | 答えへの二分探索（値を決め打ちすると判定が単調） | [[leetcode/koko-eating-bananas/main\|Koko Eating Bananas]], [[leetcode/capacity-to-ship-packages-within-d-days/main\|Capacity To Ship Packages Within D Days]] |
| **上位 k 個**、k 番目 | ヒープ、クイックセレクト | [[leetcode/top-k-frequent-elements/main\|Top K Frequent Elements]], [[leetcode/k-closest-points-to-origin/main\|K Closest Points to Origin]] |
| **全通り**列挙する | バックトラック | [[leetcode/permutations/main\|Permutations]], [[leetcode/subsets/main\|Subsets]], [[leetcode/generate-parentheses/main\|Generate Parentheses]] |

## 貪欲で解けるかは、理由を1行で言えるかで判断する

貪欲を思いついたら、コードを書く前に「**なぜこの選択で損しないか**」を1行で言う。

- 言える → 貪欲で進める。その1行が正しさの説明（交換論法: 最適解の別の選択を貪欲の選択に置き換えても悪くならない）
  - [[leetcode/container-with-most-water/main|Container With Most Water]]: 「短い壁を含む組は、どれも今より良くならない」
  - [[leetcode/best-time-to-buy-and-sell-stock-ii/main|Best Time to Buy and Sell Stock II]]: 「回数に制限がないので、正の差は全部取っても損しない」
  - [[leetcode/reorganize-string/main|Reorganize String]]: 「一番多いものが一番置きにくいので、先に一番離して置く」
- 言えない → 反例を探す前から DP を疑う
  - [[leetcode/edit-distance/main|Edit Distance]]: 「共通部分でそろえれば損しない」は理由が書けない。実際に反例（`eat` → `give`）で崩れる
  - [[leetcode/coin-change/main|Coin Change]]: 「大きい硬貨から使えば損しない」は理由が書けない。硬貨が [1, 3, 4] で 6 なら 4+1+1 より 3+3

崩れた理由が「ある選択が、ほかの部分の選択肢に影響する」なら、選び方を全部比べる必要がある → DP。

## DP の状態は、素直な再帰の引数を数えて決める

1. 全探索の再帰を頭の中で書く（最後の1手、最後の1文字で場合分け）
2. 関数の引数（状態）が何通りあるかを数える
3. 状態の数が小さく、同じ引数に何度も来るなら、メモ化すれば DP になる

例: [[leetcode/edit-distance/main|Edit Distance]] は `solve(i, j)`（それぞれ何文字目まで処理したか）で、状態は (m+1)(n+1) 通り。
