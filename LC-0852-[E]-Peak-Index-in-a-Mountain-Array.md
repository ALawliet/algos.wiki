```python
class Solution:
    def peakIndexInMountainArray(self, A: List[int]) -> int:
        L, R = 0, len(A) - 1
        while L < R:
            m = (L + R) // 2
            if A[m] < A[m + 1]:
                L = m + 1
            else:
                R = m
        return L
```