```python
def binarysearch(A, t):
  l = 0
  r = len(A) - 1

  while l <= r:
    m = (l + r) // 2

    if A[m] == t:
      return m
    elif A[m] < t:
      l = m + 1
    elif A[m] > t:
      r = m - 1
      
  return -1
```