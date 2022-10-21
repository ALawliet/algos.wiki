is it either an increasing or decreasing monotonic array?

```python
class Solution:
    def isMonotonic(self, A: List[int]) -> bool:
        inc = dec = True
        
        for i in range(len(A) - 1):
            if A[i] > A[i+1]:
                inc = False
            if A[i] < A[i+1]:
                dec = False
                
        return inc or dec
```