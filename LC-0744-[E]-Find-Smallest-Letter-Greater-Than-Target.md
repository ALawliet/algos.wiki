```python
class Solution:
    def nextGreatestLetter(self, A: List[str], T: str) -> str:
        n = len(A)
        l = 0
        r = n - 1
        
        while l <= r:
            m = (l + r) // 2
            if A[m] <= T:
                l = m + 1
            elif A[m] < T:
                l = m + 1
            elif A[m] > T:
                r = m - 1
                
        return A[0] if l == len(A) else A[l]
```

```python
class Solution(object):
    def nextGreatestLetter(self, letters, target):
        index = bisect.bisect(letters, target)
        return letters[index % len(letters)]
```