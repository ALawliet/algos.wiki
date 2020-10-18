https://leetcode.com/discuss/general-discussion/786126/Python-Powerful-Ultimate-Binary-Search-Template.-Solved-many-problems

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
```python
def binarySearchLeft(A, T):
    l, r = 0, len(A) - 1
    ans = -1
    while l <= r:
        m = (l + r) // 2
        if A[m] == T:
            ans = m # the first pass might not be the best, smallest value, so continue loop to see if we can find a better one
            r = m - 1 #
        elif A[m] < T:
            l = m + 1
        elif A[m] > T:
            r = m - 1 #
    return ans
```

first bad version, k closest, first smallest greater, first and last position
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
            return l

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

```python
def binarysearch_leftmost(A, n, T):
  l = 0
  r = n #

  while l < r: #
    m = (l + r) // 2

    if A[m] < T:
      l = m + 1
    else: #
      r = m #
      
  return l #
```

```python
def binarysearch_rightmost(A, n, T):
  l = 0
  r = n

  while l < r:
    m = (l + r) // 2

    if A[m] > T:
      r = m
    else:
      l = m + 1
      
  return r - 1 #
```