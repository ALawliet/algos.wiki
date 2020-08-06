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
def binarysearch_leftmost(A, n, T):
  l = 0
  r = n - 1

  while l <= r:
    m = (l + r) // 2

    if A[m] < T:
      l = m + 1
    elif A[m] > T:
      r = m - 1
      
  return l
```

```python
def binarysearch_rightmost(A, n, T):
  l = 0
  r = n - 1

  while l <= r:
    m = (l + r) // 2

    if A[m] < T:
      l = m + 1
    elif A[m] > T:
      r = m
      
  return r-1
```