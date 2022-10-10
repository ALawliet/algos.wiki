![](https://leetcode.com/problems/kth-missing-positive-number/Figures/1539/binary.png)

```python
class Solution:
    def findKthPositive(self, A: List[int], k: int) -> int:
        n = len(A)
        l = 0
        r = n
        while l < r:
            m = (l + r) // 2
            numMissPos = A[m] - m - 1
            if numMissPos < k:
                l = m + 1
            else:
                r = m
        return l + k
```