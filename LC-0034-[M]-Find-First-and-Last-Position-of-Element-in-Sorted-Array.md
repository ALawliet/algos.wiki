arrow points to _most (< = leftmost, set l) (> = rightmost, set r)

```python
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def binarySearchLeft(A, T):
            n = len(A)
            l, r = 0, n
            while l < r:
                m = (l + r) // 2
                if A[m] < T:
                    l = m + 1
                else:
                    r = m
            return l

        def binarySearchRight(A, T):
            n = len(A)
            l, r = 0, n
            while l < r:
                m = (l + r) // 2
                if A[m] > T:
                    r = m 
                else:
                    l = m + 1
            return r - 1

        l, r = binarySearchLeft(nums, target), binarySearchRight(nums, target)
        return [l, r] if l <= r else [-1, -1]
```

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
        last = first_pos(A, T + 1) - 1 # magic index
        if first <= last:
            return [first, last]
        return [-1, -1]  
```