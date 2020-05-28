* it's titled wrong, since order matters it's actually a PERMUTATION sum

just like Coin Change 2 (num ways to make change given unlimited denoms) but since this one is a count PERMUTATION sum and coin change is a count COMBINATION sum, the difference is switching the for loops around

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