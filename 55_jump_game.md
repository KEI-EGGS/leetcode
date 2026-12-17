# 55. Jump Game

https://leetcode.com/problems/jump-game/

---

## Step 1

「どこに飛ぶか」を決めるのではなく，各マスについて「ここに届くか」を辞書に塗っていく形で書いてみた．
届いているマス `i` から `nums[i]` 以内のマスを全部 True にして，最後のマスが True かを返す．

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        can_reach = defaultdict(bool)
        can_reach[0] = True
        for i, num in enumerate(nums):
            if can_reach[i] == False:
                continue
            for j in range(num + 1):
                can_reach[i + j] = True
        return can_reach[len(nums) - 1]
```

結果は TLE

外側 n 回 × 内側 `nums[i]` 回 → O(n · max(nums))．`nums[i]` は最大 10⁵ なので実質 O(n²)．
辞書も n 個のキーを持つので空間 O(n)．

---

## Step 2

### 考え方

届くマスは必ず先頭からの連続した区間になる（途中に穴はできない）．
マス `i` に届くなら `0 〜 i` は全部届いているので，「どこまで届くか」の右端 1 つだけ持てばよい．

左から順に見て，いまのマスが右端の内側なら右端を `max(right, i + nums[i])` で伸ばす．
右端の外側にあるマスに来たら，そこから先は二度と届かないので False．

### O(n) の形

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        can_reach = 0
        for i, num in enumerate(nums):
            if i > can_reach:
                continue
            can_reach = max(can_reach, i + num)
        return can_reach >= len(nums) - 1
```

`O(n)` 時間 / `O(1)` 空間．各マスを 1 回見て，持つのは整数 1 つ

### `continue` と `return False`

上のコードは `i > can_reach` になったあとも最後までループを回している．
右端は伸びないので答えは変わらないが，届かないと分かった時点でやることはない．
`return False` で抜けるようにした．そうするとループを抜けた時点で全マスに届いたことが確定するので，最後は `return True` でよい．

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        can_reach = 0
        for i, num in enumerate(nums):
            if i > can_reach:
                return False
            can_reach = max(can_reach, i + num)
        return True
```

---

## Step 3

ノーエラー・3回連続：3分 / 45秒 / 35秒

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        can_reach = 0
        for i, num in enumerate(nums):
            if i > can_reach:
                return False
            can_reach = max(can_reach, i + num)
        return can_reach >= len(nums) - 1
```
