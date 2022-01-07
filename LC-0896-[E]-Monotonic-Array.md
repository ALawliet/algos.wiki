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
    
    def isMonotonic2Pass(self, A):
        return (all(A[i] <= A[i+1] for i in range(len(A)-1)) or all(A[i] >= A[i+1] for i in range(len(A)-1)))
```