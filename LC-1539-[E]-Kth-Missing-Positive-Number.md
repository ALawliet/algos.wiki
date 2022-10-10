![](https://leetcode.com/problems/kth-missing-positive-number/Figures/1539/binary.png)

```python
class Solution:
    def findKthPositive(self, A: List[int], k: int) -> int:
        l = 0
        r = len(A)
        while l < r:
            m = (l + r) // 2
            numMissingPositives = A[m] - m - 1
            if numMissingPositives < k:
                l = m + 1
            else:
                r = m
        return l + k
```