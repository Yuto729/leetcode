---
tags:
  - leetcode
date: 2026-10-27
url: https://leetcode.com/problems/top-k-frequent-words/
difficulty: Medium
---

# 692. Top K Frequent Words

Given an array of strings `words` and an integer `k`, return the `k` most frequent strings.

Return the answer sorted by the frequency from highest to lowest. Sort the words with the same frequency by their lexicographical order.

Example 1:
Input: words = ["i","love","leetcode","i","love","coding"], k = 2
Output: ["i","love"]
Explanation: "i" and "love" are the two most frequent words.
Note that "i" comes before "love" due to a lower alphabetical order.

Example 2:
Input: words = ["the","day","is","sunny","the","the","the","sunny","is","is"], k = 4
Output: ["the","is","sunny","day"]
Explanation: "the", "is", "sunny" and "day" are the four most frequent words, with the number of occurrence being 4, 3, 2 and 1 respectively.

## まとめ（後で読む用）

- 位置づけ: ヒープの「サイズ k に保ち、溢れたら取り出す」型。一覧は [[leetcode/notes/ヒープ|ヒープ]]
- key `(-freq, word)` の小さい順が、そのまま「良い順」（頻度が高い順、同じ頻度なら辞書順）
- サイズ k のヒープでは、一番悪いものを一番上に置いて捨てる。一番悪いもの = key の最大 → max-heap
- min-heap でやるなら「悪いほうが小さい」比較が要る。頻度は符号を変えれば済むが、文字列は符号を反転できないので、`__lt__` を書いたクラスが要る
- 一番短いのは、全部を heapify して k 回取り出す版。O(n + u + k log u)
- `heapq.heappush_max` / `heappop_max` は Python 3.14 で入った関数。古い版では使えない

## Step1

### 考えたこと（コメントに書いた順）

```
# heap: key -> freq
# heappush((freq, word))
# 長さを超えたらfreqが小さいものからpopする
# 全wordを処理したら、今度は頻度が多い順に並べる
# max heapにするか、このままやるか
# max heapにしてpopするとlexicographical orderの逆になってしまう
# min heapのままだと最終的に逆順にしないといけない。そのときにlexicographical orderが崩れる
# そもそも、「長さを超えたらfreqが小さいものからpopする」のときに同じ頻度の単語があったら辞書的に小さい方がpopされてしまうので最初からミス
# 同じ頻度なら辞書順に大きいものからpopされないといけない -> max heap?
# max heapで同じ挙動にするには -> (-freq, word)
# 全wordを処理したら、popしていく。(頻度の少なさ, 辞書的に大きい)で取り出されるので、最終的に逆順にする必要がある
```

- 最初の `(freq, word)` の min-heap は、溢れたときに捨てるもの（頻度が同じなら辞書順で大きいほう）と、heap の一番上（辞書順で小さいほう）が食い違う。それに気づいて、捨てる順に合う key を探した
- 捨てたい順 = 「頻度が少ない、同じなら辞書順で大きい」= `(-freq, word)` の大きい順 → max-heap

### 最初のコード（max-heap）

```py
class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        word_to_freq = defaultdict(int)
        for word in words:
            word_to_freq[word] += 1
        
        top_k_freq = []
        for word, freq in word_to_freq.items():
            heapq.heappush_max(top_k_freq, (-freq, word)) # key = (-freq, word)

            if len(top_k_freq) > k:
                # pop least freqent word
                heapq.heappop_max(top_k_freq)
        
        result = []
        while top_k_freq: # O(klogk)
            _, word = heapq.heappop_max(top_k_freq)
            result.append(word)
        
        return result[::-1]
```

単語の種類を u とすると、計算量は次のとおり。

```
数える:            O(n)
ヒープに入れる:    O(u log k)
最後に取り出す:    O(k log k)
合計: O(n + u log k)   （k ≤ u なので k log k は吸収される）
```

空間 O(u + k)。数え上げて並べ替えた結果と、ランダムな 5000 ケースで一致した（Python 3.15 で実行）。

面接での説明: "Sorting by (-freq, word) gives the best-first order, so the worst of my k candidates is the max. I keep a max-heap of size k and pop the max whenever it grows past k."

## Step2

### 全部を heapify して k 回取り出す（一番短い）

key `(-freq, word)` の小さい順が良い順なので、普通の min-heap から順に取り出すだけでよい。逆順も要らない。

```py
class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        word_to_freq = Counter(words)
        heap = [(-freq, word) for word, freq in word_to_freq.items()]
        heapq.heapify(heap)                                    # O(u)
        return [heapq.heappop(heap)[1] for _ in range(k)]      # O(k log u)
```

時間 O(n + u + k log u)、空間 O(u)。

### サイズ k の min-heap（`heappush_max` を使わない）

```py
class Entry:
    def __init__(self, freq, word):
        self.freq = freq
        self.word = word

    def __lt__(self, other):
        # 悪いほうが小さい: 頻度が低いほど悪い。同じ頻度なら辞書順で後ろほど悪い
        if self.freq != other.freq:
            return self.freq < other.freq
        return self.word > other.word

class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        word_to_freq = Counter(words)
        top_k = []
        for word, freq in word_to_freq.items():
            heapq.heappush(top_k, Entry(freq, word))
            if len(top_k) > k:
                heapq.heappop(top_k)                  # 一番悪いものを捨てる

        result = []
        while top_k:
            result.append(heapq.heappop(top_k).word)  # 悪い順に出る
        return result[::-1]
```

時間 O(n + u log k)、空間 O(u + k)。max-heap 版と計算量も動きも同じ。

### 面接での出し方

| 書き方 | 時間 | 向いている場面 |
|---|---|---|
| 並べ替え `sorted(word_to_freq, key=lambda w: (-word_to_freq[w], w))[:k]` | O(u log u) | 最初に言う素直な解法 |
| 全部を heapify | O(u + k log u) | 短く確実に書きたいとき |
| サイズ k の heap | O(u log k) | u がとても大きく k が小さいとき。データが流れてくるときはこれしか使えない |

並べ替えを言ってから heapify 版で書き、「u が巨大なら」と聞かれたらサイズ k の heap を説明する。

### 関連問題

- [[leetcode/top-k-frequent-elements/main|Top K Frequent Elements]]: 同じ問題で、同じ頻度の並びを問わない。だから `(-freq, num)` をそのまま使えた
- [[leetcode/k-closest-points-to-origin/main|K Closest Points to Origin]]: サイズ k の heap を `-距離` で max-heap にする。同じ考え方
- [[leetcode/notes/ヒープ|ヒープ]]: ヒープの5つの使い方の一覧

## Step3
