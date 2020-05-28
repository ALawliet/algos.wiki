* it's actually titled wrong since order matters it's a Permutation Sum

just like Coin Change 2 (num ways to make change given unlimited denoms)

```python
class Solution:
    def combinationSum4(self, nums: List[int], target: int) -> int:
        T = [0] * (target + 1)

        T[0] = 1
       
        for i in range(1, target + 1):
             for n in nums:
                if n <= i:
                  T[i] += T[i-n]

        return T[-1]
```