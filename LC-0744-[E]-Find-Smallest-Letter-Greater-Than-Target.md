if the letters are sorted (hint: binary search), then the smallest letter greater than target is just the first letter greater than target (regular binary search)

```python
class Solution:
    def nextGreatestLetter(self, a: List[str], target: str) -> str:
        n = len(a)
        L = 0
        R = n - 1
        ans = a[0]
        while L <= R:
            mid = (L+R) // 2
            if a[mid] > target:
                ans = a[mid]
                R = mid - 1
            else:
                L = mid + 1
        return ans
```

```python
class Solution:
    def nextGreatestLetter(self, A: List[str], T: str) -> str:
        n = len(A)
        l = 0
        r = n - 1
        
        while l <= r:
            m = (l + r) // 2
            if A[m] == T:
                l = m + 1
            elif A[m] < T:
                l = m + 1
            elif A[m] > T:
                r = m - 1
                
        return A[0] if l == len(A) else A[l]
```

```python
class Solution(object):
    def nextGreatestLetter(self, A, T):
        l = bisect.bisect(A, T)
        return A[l % len(A)]
```