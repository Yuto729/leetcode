# 166. Fraction to Recurring Decimal

Given two integers representing the `numerator` and `denominator` of a fraction, return the fraction in string format.

If the fractional part is repeating, enclose the repeating part in parentheses.

If multiple answers are possible, return any of them.

It is guaranteed that the length of the answer string is less than `10^4` for all the given inputs.

## 気づくポイント

- 筆算（long division）をそのままやる。次の1桁と次の余りは、今の余り r だけで決まる（`divmod(r * 10, d)`）
- だから**同じ余りがもう一度出たら、そこから先の桁は同じ並びで繰り返す**。桁の並びを照合するのではなく、桁を作っている状態（余り）を見る
- 余りは 1〜d−1 の d−1 通りしかないので、d−1 桁以内に「余りが 0 になって割り切れる」か「余りが繰り返す」のどちらかになる（鳩の巣原理）
- 「余り → その余りから作った桁が何番目か」を dict で覚えておけば、繰り返しの始まりの位置が分かる。Linked List Cycle や Happy Number と同じ「同じ状態がまた出たら循環」の型

## 手順

1. `numerator == 0` なら `"0"`
2. 符号は `(numerator < 0) != (denominator < 0)` で決め、両方を絶対値にする
3. `integer_part, remainder = divmod(numerator, denominator)`。`remainder == 0` なら整数部だけ返す
4. `remainder` が 0 でなく、まだ dict にない間:
   - `remainder_to_index[remainder] = len(digits)`（この余りから作る桁の位置）
   - `digit, remainder = divmod(remainder * 10, denominator)` で1桁出す
5. 抜けたとき `remainder == 0` なら割り切れた。そうでなければ `start = remainder_to_index[remainder]` から後ろが循環節なので `digits[:start] + "(" + digits[start:] + ")"`
6. 時間 O(d)（余りの種類の数）、空間 O(d)（dict と桁）

## エッジケース

- `0, -5` → `"0"`（`-0` にしない。最初に返す）
- `2, 1` → `"2"`（割り切れる。小数点を付けない）
- `1, 2` → `"0.5"`（有限小数。循環なし）
- `-50, 8` → `"-6.25"`、`7, -12` → `"-0.58(3)"`（片方だけ負）
- `-1, -3` → `"0.(3)"`（両方負なら正）
- `1, 6` → `"0.1(6)"`（循環が途中から始まる）
- `1, 333` → `"0.(003)"`（小数点の直後に 0 が続く。r * 10 < d の間も 0 の桁を出す）
- `4, 333` → `"0.(012)"`（余りは 4 → 40 → 67 → 4）
- `1, 14` → `"0.0(714285)"`（0 の桁の直後から循環が始まる。余りは 1 → 10 → 2 → 6 → 4 → 12 → 8 → 10。0 の桁を出した後の余り 10 も記録していないと、循環の始まりを見逃して `"0.07(142857)"` になる）
- `22, 7` → `"3.(142857)"`（整数部がある循環）
- `-2147483648, 1` → `"-2147483648"`、`-1, -2147483648` → 有限小数。Java/C++ では `abs(INT_MIN)` があふれるので long にしてから絶対値を取る（Python は多倍長なので問題ない）

## 自分の解き方

ヒント 1・2（筆算をやってみる、4/9 と 4/333 を比べる）を見るまでは、循環を桁の並びの prefix match で探そうとしていた。ヒントのあと余りで判定する方針にして、print デバッグでエッジケースを直しながら Accept（52分）。

- 内側の `while remainder < denominator` で、余りを 10 倍しても割れない間は 0 の桁を足している。1ステップで1桁だけ出すようにすれば、この内側のループは要らない（模範解答）
- `remainder_to_position[remainder] = len(decimal_digits)` で「この余りから作る桁の位置」を覚えているのは模範解答と同じ
- **バグ（Accept 後に見つけた）**: 内側のループで 0 の桁を出している間の余り（10 倍しただけの余り）を dict に入れていない。循環がその余りから始まると見逃し、1周遅れで次に記録した余りで止まる。`1 / 14` は `"0.07(142857)"` を返す（値は同じだが、期待値は `"0.0(714285)"`）。分母が 2 か 5 を約数に持ち、0 の桁の直後から循環が始まる分数で起きる。LeetCode のテストにたまたま無かったので通った
  - 直し方: 1 回のループで 0 の桁も含めて 1 桁だけ出し、出す前に毎回その余りを記録する（模範解答）。**状態（余り）は1つ残らず記録する**のがこの型の約束

```py
class Solution:
    def fractionToDecimal(self, numerator: int, denominator: int) -> str:
        if numerator == 0:
            return "0"

        sign = ""
        if numerator < 0 or denominator < 0:
            sign = "-" if not (numerator < 0 and denominator < 0) else ""
            numerator = abs(numerator)
            denominator = abs(denominator)
        quotient = numerator // denominator
        remainder = numerator % denominator
        if remainder == 0:
            return sign + str(quotient)

        # 0 < remainder < denominator
        # remainderがすでに出てきた値かどうかをチェックすれば繰り返しているかどうかがわかる
        def process_remainder(remainder):
            decimal_digits = []
            remainder_to_position = {}
            remainder_to_position[remainder] = 0
            while remainder > 0:
                while remainder < denominator:
                    if remainder * 10 < denominator:
                        decimal_digits.append(str(0))
                    remainder *= 10

                # remainder >= denominator
                decimal_digits.append(str(remainder // denominator))
                remainder = remainder % denominator
                if remainder in remainder_to_position:
                    # decimal_digitsは次から繰り返す
                    position = remainder_to_position[remainder]
                    return position, decimal_digits

                remainder_to_position[remainder] = len(decimal_digits)

            return None, decimal_digits

        position, decimal_digits = process_remainder(remainder)
        if position is not None:
            return sign + str(quotient) + "." + "".join(decimal_digits[:position]) + "(" + "".join(decimal_digits[position:]) + ")"

        return sign + str(quotient) + "." + "".join(decimal_digits)
```

## 模範解答

```py
class Solution:
    def fractionToDecimal(self, numerator: int, denominator: int) -> str:
        if numerator == 0:
            return "0"
        sign = "-" if (numerator < 0) != (denominator < 0) else ""
        numerator, denominator = abs(numerator), abs(denominator)

        integer_part, remainder = divmod(numerator, denominator)
        if remainder == 0:
            return sign + str(integer_part)

        digits = []
        remainder_to_index = {}  # この余りから作る桁が digits の何番目に入るか
        while remainder != 0 and remainder not in remainder_to_index:
            remainder_to_index[remainder] = len(digits)
            digit, remainder = divmod(remainder * 10, denominator)
            digits.append(str(digit))

        if remainder == 0:
            return f"{sign}{integer_part}." + "".join(digits)
        start = remainder_to_index[remainder]
        return f"{sign}{integer_part}." + "".join(digits[:start]) + "(" + "".join(digits[start:]) + ")"
```

上のエッジケースは、`1, 14` を除いて自分の解き方・模範解答のどちらも通ることを確かめた。分子・分母とも −300〜300 の全分数で比べると、自分の解き方は値は全部正しいが、`1, 14` の形で循環節の始まりがずれるものがある。

### 余りを桁を出す前に記録する理由

dict の意味を「余り r → r から作る桁が digits の何番目か」と決めているから。r から作る桁はこれから `digits` の末尾に入るので、その位置は出す前の `len(digits)`。同じ r がまた出たら、その位置から同じ桁の並びが繰り返す。

- 判定（`not in`）→ 記録 → 桁を出す、の順にすると、最初の余りも 0 の桁を作る余りも含め、すべての余りが1回ずつ記録される
- 繰り返しを見つけた時点ではまだ桁を出していないので、余計な桁が `digits` に入らない
