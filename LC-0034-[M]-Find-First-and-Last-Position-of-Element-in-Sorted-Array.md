```python
class Solution:
    def searchRange(self, A: List[int], T: int) -> List[int]:
        def first_pos(a, x):
            n = len(a)
            ans = n # first >= x, smallest value greater than
            L, R = 0, n - 1
            while L <= R:
                m = (L + R) // 2
                if a[m] >= x:
                    ans = m
                    R = m - 1
                else:
                    L = m + 1
            return ans
        
        first = first_pos(A, T)
        last = first_pos(A, T + 1) - 1
        if first <= last:
            return [first, last]
        return [-1, -1]  
```

```python
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def binarySearchLeft(A, T):
            l, r = 0, len(A) - 1
            while l <= r:
                m = (l + r) // 2
                if A[m] == T:
                    r = m - 1 # go left
                elif A[m] < T:
                    l = m + 1
                elif A[m] > T:
                    r = m - 1
            return l #

        def binarySearchRight(A, T):
            l, r = 0, len(A) - 1
            while l <= r:
                m = (l + r) // 2
                if A[m] == T:
                    l = m + 1 # go right
                elif A[m] < T:
                    l = m + 1
                elif A[m] > T:
                    r = m - 1
            return r #

        l, r = binarySearchLeft(nums, target), binarySearchRight(nums, target)
        return (l, r) if l <= r else [-1, -1]
```