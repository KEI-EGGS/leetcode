# 2. Add Two Numbers

https://leetcode.com/problems/add-two-numbers/

---

## Step 1

先頭にダミーのノードを置いて，繰り上がりを持ちながら 1 桁ずつ進む形で書いた．
2 つのリストを同時にたどり，桁の和から新しいノードを作って後ろにつなぐ．
長さが違う場合は，片方が尽きたらもう片方の値だけを使う分岐で対応した．

```python
class Solution:
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        dummy = ListNode()
        node = dummy
        is_digit = False
        while l1 or l2:
            if l1 and l2:
                total = l1.val + l2.val
                l1 = l1.next
                l2 = l2.next
            elif l1:
                total = l1.val
                l1 = l1.next
            else:
                total = l2.val
                l2 = l2.next
            if is_digit:
                total += 1
            is_digit = total > 9
            node.next = ListNode(total % 10)
            node = node.next
        if is_digit:
            node.next = ListNode(1)
        return dummy.next
```

### 詰まったところ

最初は 2 つのリストが同じ長さの場合だけを考えて，分岐なしで `total = l1.val + l2.val` と書いていた．
長さが違う入力に対応しようとすると，「両方ある／l1 だけ／l2 だけ」で値の取り方と進め方を分ける必要があり，
同じ形の処理を 3 回書くことになる．上のコードがその形で，ループの本体が長く，書きながら面倒だと感じていた．

名前も中身と合っていない．`is_digit` に入っているのは「繰り上がりがあるか」で，桁かどうかではない．

---

## Step 2

Step 1 の 3 分岐は，「無い方を 0 とみなす」1 行ずつに置き換えた．

```python
digit1 = l1.val if l1 else 0
digit2 = l2.val if l2 else 0
```

進めるときも同じ形で `l1 = l1.next if l1 else None` とすれば，どちらが残っているかの分岐はいらない．
短い方は 0 を足しながら一緒に進むだけになる．

繰り上がりは bool ではなく 0 か 1 の整数にした．
足し算にそのまま混ぜられるので `if is_digit: total += 1` が消える．

最後の繰り上がりは Step 1 と同じくループの後で 1 ノード足した．
`while l1 or l2 or carry:` としてループの中で処理する書き方もあるが，
「最後に 1 桁増えることがある」のがコードの上で見える方を選んだ．

あわせて名前を直した．

- `is_digit` → `carry`（持っているのは繰り上がり）
- `total` → `digit_sum`（いま見ている桁の和．`total` だと全体の合計にも読める）

```python
class Solution:
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        dummy = ListNode()
        node = dummy
        carry = 0
        while l1 or l2:
            digit1 = l1.val if l1 else 0
            digit2 = l2.val if l2 else 0
            digit_sum = digit1 + digit2 + carry
            carry = digit_sum // 10
            node.next = ListNode(digit_sum % 10)
            node = node.next
            l1 = l1.next if l1 else None
            l2 = l2.next if l2 else None
        if carry == 1:
            node.next = ListNode(1)
        return dummy.next
```

繰り上がりは `carry = 1 if digit_sum > 9 else 0` でも書けるが，`digit_sum // 10` にした．
10 で割った商が繰り上がり，余りが桁，という対応が次の行の `digit_sum % 10` と対になる．

長さを m，n として，時間は O(max(m, n))．短い方は 0 として一緒に進むので，常に長い方の長さで決まる．
出力のリストを除けば，追加で持つのは `carry` と `node` だけなので O(1)．

---

## Step 3

ノーエラー・3回連続：2分21秒 / 2分50秒 / 1分31秒

```python
class Solution:
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        dummy = ListNode()
        node = dummy
        carry = 0
        while l1 or l2:
            digit1 = l1.val if l1 else 0
            digit2 = l2.val if l2 else 0
            digit_sum = digit1 + digit2 + carry
            carry = digit_sum // 10
            node.next = ListNode(digit_sum % 10)
            node = node.next
            l1 = l1.next if l1 else None
            l2 = l2.next if l2 else None
        if carry == 1:
            node.next = ListNode(1)
        return dummy.next
```

---
---

## Step 4 修正版（レビュー反映）

- `None` の判定は `is not None` で書く（真偽値で見ると `0` や `[]` と区別できない）
- 「あれば足して進める」を `if l1 is not None:` のブロックにまとめ，値の取得と `next` への移動を 1 か所にした
- 商と余りは `divmod` で同時に取る

```python
class Solution:
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        dummy = ListNode()
        node = dummy
        carry = 0
        while l1 is not None or l2 is not None:
            digit_sum = carry
            if l1 is not None:
                digit_sum += l1.val
                l1 = l1.next
            if l2 is not None:
                digit_sum += l2.val
                l2 = l2.next
            carry, digit = divmod(digit_sum, 10)
            node.next = ListNode(digit)
            node = node.next
        if carry == 1:
            node.next = ListNode(1)
        return dummy.next
```
