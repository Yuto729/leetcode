## 解き直しメモ（2026-10-16）

```py
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        window_left = 0
        window_chars = set()
        max_length = 0
        for window_right in range(len(s)):
            # window = s[window_left: window_right]
            while s[window_right] in window_chars:
                window_chars.remove(s[window_left])
                window_left += 1
            window_chars.add(s[window_right])
            max_length = max(max_length, window_right - window_left + 1)
        return max_length
```

計算量：時間 O(n)（各文字が window に入るのも出るのも1回ずつ）、空間 O(min(n, m))（m は文字の種類の数）。

### 文字列の問題は、まず ASCII かどうかを確認する
- 答えの長さ L は、window の文字がすべて異なるので L <= min(n, 文字の種類の数)
- ASCII なら L <= 128 で、n に関係なく定数。Unicode なら約110万種類あるので、L は n と同じオーダーになりうる
- 計算量の見積もりが変わるので、コードの前に確認する："Can I assume the input is ASCII?"。"What changes if it's Unicode?" にも答えられるようにする（set ならそのまま動く。配列で持つなら大きさが変わる）

### 部分文字列を返すときは、開始位置だけ覚える
- `max_substring = s[window_left: i + 1]` を更新のたびにやると、スライスはコピーなので長さ L のコストがかかる。合計 1 + 2 + … + L = O(L^2)。Unicode で L = n なら O(n^2)
- 開始位置を覚えて、最後に1回だけ切り出す

```py
if window_right - window_left + 1 > max_length:
    max_length = window_right - window_left + 1
    best_start = window_left
...
return s[best_start: best_start + max_length]
```

- 求められていない処理（部分文字列）を黙って書くと、消し忘れの変数に見える。書くならひとこと言う。本番では聞かれてから足すほうが無難

### テストケースは分岐ごとの最小から
- `"" -> 0`、`"a" -> 1`、`"    " -> 1`（全部同じ文字）、`"s45" -> 3`（重複なし）
- `"abb" -> 2`：while で2文字消す分岐
- `"dvdf" -> 3`：重複が出ても window を全部捨てず、左だけ縮めることの確認（全部捨てる誤った実装だと 2）
- `"pwwkew" -> 3`：答えが先頭から始まらない
- 同じ分岐しか通らないケースを並べない（`"s45"` と `"$5s"` は同じ）

### トレースは、列をコードの変数に合わせて最後まで埋める
- 「longest」の列にいまの window を書くと、`max_length` と別物になる。列名は変数名に合わせる
- 途中を「...」で終えない

s = "pwwkew"

| i | window_left | window_chars | max_length |
|---|---|---|---|
| 0 | 0 | p | 1 |
| 1 | 0 | pw | 2 |
| 2 | 2 | w | 2 |
| 3 | 2 | wk | 2 |
| 4 | 2 | wke | 3 |
| 5 | 3 | kew | 3 |

### フォローアップ
- inner while を無くせる？ → 文字ごとに最後に出た位置を dict に持ち、left を一気に飛ばす。`"abba"` で left が左に戻らないよう `left = max(left, last[c] + 1)` にする
- 部分文字列を返して → 上の開始位置の方法
- 異なる文字が最大 k 種類なら？ → 同じ sliding window で条件を変える（LeetCode 340）

## Step1
sの長さは10^4 => N^2だと遅い. O(N)で解けると良さそう.
直感的には, スライディングウィンドウを使って各ウィンドウ内にある文字がユニークになるようにしていけば良さそうだとわかった.
現在のウィンドウの中に文字があるかどうか => 辞書かsetでO(1)で判断できる.
このような考えのもと以下のようなコードを書いたがクリアできず断念.
```py
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        current_window = {}

        left = 0
        right = 0
        max_length = 0
        while left <= right < len(s):
            if s[right] in current_window:
                # ここでmaxを更新すると文字数が1の入力でうまくいかない. 
                if right - left > max_length:
                    max_length = right - left
                
                index_of_same_char = current_window[s[right]]
                left = index_of_same_char + 1

                # 厳密にはここで重複がなくなるまでスライドさせないといけないから初期化してはいけない.
                # left以下のインデックスをdictから消したいけどそれは難しい.
                current_window = {}
                
            else:
                current_window[s[right]] = right
                right += 1
            
        return max_length

```


一旦解答を見てみる.
https://leetcode.com/problems/longest-substring-without-repeating-characters/solutions/5111376/video-3-ways-to-solve-this-question-slid-uupi


```py
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        # setを用いる.
        last_seen_char = set()

        left = 0
        right = 0
        max_length = 0
        while right < len(s):
            if s[right] in last_seen_char:  
                # 重複が発生したら, 一番左の文字をwindowから外していく.
                last_seen_char.remove(s[left])
                left += 1

            else:
                max_length = max(max_length, right - left + 1)
                last_seen_char.add(s[right])
                right += 1
            
        return max_length
```

## Step2

refs. https://github.com/olsen-blue/Arai60/pull/49/files, https://github.com/docto-rin/leetcode/pull/49/files

１つ目の失敗した解法と同じように**dict**を使う方法.
上記の解法を参考にした.
```py
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        char_to_index = {}

        left = 0
        right = 0
        max_length = 0
        while right < len(s): # ここは普通にforで良かった....
            """
            s[right]がキーとして存在 & valueがleftより大きいという条件で考えれば,
            dictからleft以下のインデックスを消す必要がなくなる.
            
            上記解法の中には, left = max(left, char_to_index[s[right]] + 1)としているものもあったが, if文で予めleft以上かどうかを判定するほうが, 直感的にわかりやすい.
            """

            if (idx := char_to_index.get(s[right], -1)) >= left:
                left = idx + 1
                left = char_to_index[s[right]] + 1

            max_length = max(max_length, right - left + 1)
            char_to_index[s[right]] = right
            right += 1
    
        return max_length
```


## Step3
setを使うやつ.

```py
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last_seen_char = set()
        
        left = 0
        right = 0
        max_length = 0

        while right < len(s):
            if s[right] in last_seen_char:
                last_seen_char.remove(s[left])
                left += 1

            else:
                last_seen_char.add(s[right])
                max_length = max(max_length, right - left + 1)
                right += 1
        
        return max_length
```
