if the letters are sorted (hint: binary search), then the smallest letter greater than target is just the first letter greater than target (regular binary search)

- We add a variable first_position to keep track of the latest valid mid index.
- We do not stop when finding out the target number, but continue searching on the left side.

```python
def find_first_pos(arr, target):
    left = 0
    right = len(arr) - 1

    first_position = -1     # keep track of the latest valid mid position
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            first_position = mid
            right = mid - 1     # continue searching to the left
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return first_position
```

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