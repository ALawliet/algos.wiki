```python
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def binarySearchLeft(A, T):
            l, r = 0, len(A) - 1
            while l <= r:
                m = (l + r) // 2
                if A[m] == T:
                    r = m - 1 #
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
                    l = m + 1 #
                elif A[m] < T:
                    l = m + 1
                elif A[m] > T:
                    r = m - 1
            return r #

        l, r = binarySearchLeft(nums, target), binarySearchRight(nums, target)
        return (l, r) if l <= r else [-1, -1]
```