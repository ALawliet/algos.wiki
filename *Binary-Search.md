- https://leetcode.com/discuss/general-discussion/786126/Python-Powerful-Ultimate-Binary-Search-Template.-Solved-many-problems
- https://medium.com/swlh/binary-search-cheat-sheet-for-coding-interviews-9c5425af357e
- https://www.geeksforgeeks.org/variants-of-binary-search/

```python
def binarysearch(A, n, T):
  l = 0
  r = n - 1

  while l <= r:
    m = (l + r) // 2

    if A[m] == T:
      return m
    elif A[m] < T:
      l = m + 1
    elif A[m] > T:
      r = m - 1
      
  return -1
```

binary search first (most common template)
```python
def binarysearch_first(A, T):
  l = 0
  r = n

  while l < r:
    m = (l + r) // 2

    if cond_not_met():
      l = m + 1 # check right
    else:
      r = m     # check left

  return l
```
```
l = bisect.bisect_left(A, T)
```

smallest greater than
```python
class Solution:
    def nextGreatestLetter(self, A: List[str], T: str) -> str:
        n = len(A)
        L = 0
        R = n - 1

        ans = A[0]

        while L <= R:
            m = (L + R) // 2

            if A[m] > T:
                ans = A[m]
                R = m - 1
            else:
                L = m + 1

        return ans
```

```python
                       v
# usually it's like FFFTTT and you want to find the first T met which is after the last F where it fails L = F + 1 or the first where it passes R = m

def binarysearch(A):
  l, r = 0, cols - 1 # n-1?
  while l < r:
    m = (l + r ) // 2
    if binaryMatrix.get(row, m) == 0:
      l = m + 1
    else:
      r = m
  return l

def firstBadVersion(self, n):
  l, r = 0, n # isBadVersion(n) can be included
  while l < r:
    m = (l + r) // 2
    if isBadVersion(m) == False:
      l = m + 1
    else:
      r = m
  return l

def firstBadVersion(self, n):
  l, r = 0, n
  while l < r:
    m = (l + r) // 2
    if isBadVersion(m):
      r = m
    else:
      l = m + 1
  return l

def firstBadVersion(self, n):
  l, r = 0, n - 1
  while l <= r:
    m = (l + r) // 2
    if isBadVersion(m) == False:
      l = m + 1
    else:
      r = m - 1
  return l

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

- the mouth of the arrow points to where it should go e.g. leftmost, >=, go left
- here we are looking for a specific target in the whole array so we use >= and r = m - 1 instead of r = m
```python
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def binarysearch_left(A, T):
            l, r = 0, len(A) - 1
            while l <= r:
                m = (l + r) // 2
                if A[m] >= T:
                    r = m - 1 # <--
                else:
                    l = m + 1
            return l

        def binarysearch_right(A, T):
            l, r = 0, len(A) - 1
            while l <= r:
                m = (l + r) // 2
                if A[m] <= T:
                    l = m + 1 # -->
                else:
                    r = m - 1
            return r

        l, r = binarysearch_left(nums, target), binarysearch_right(nums, target)
        return (l, r) if l <= r else [-1, -1]
```
