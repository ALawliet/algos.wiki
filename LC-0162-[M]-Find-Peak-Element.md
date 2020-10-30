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
        while L < R: # < because we want to check prev without oob
            m = (L + R + 1) // 2 # + 1 < because we want to check prev without oob
            if A[m-1] > A[m]: # 3 > 1 so go to the left
                R = m - 1
            else:
                L = m
        # broke out of the L < R loop so L == R so we can return either L or R
        return L
```

find the last T (rightmost)
```python
class Solution:
    def peakIndexInMountainArray(self, A: List[int]) -> int:
        n = len(A)
        L, R = 0, n - 1 # to compare with next
        while L < R:
            m = (L + R) // 2
            if A[m] < A[m+1]:
                L = m + 1
            else:
                R = m # will keep moving left until it finds the first A[m] >= A[m+1]
        return R # or L because R == L
```