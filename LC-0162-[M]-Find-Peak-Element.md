```python
        T T T F
nums = [1,2,3,1]
```

- start with a template for a rightmost binary search (leftmost is trickier because of the +1 middle index)
- understand you need to compare [m] to the next [m+1] so it must be L < R and R = m

find the first F (leftmost)
```python
class Solution:
    def findPeakElement(self, A: List[int]) -> int:
        n = len(A)
        L, R = 0, n - 1
        while L < R:
            m = (L + R) // 2
            if A[m] < A[m+1]:
                L = m + 1
            else:
                R = m 
        return R
```