https://www.youtube.com/watch?v=84a8fQp5hJA&ab_channel=Errichto

yes
```python
class Solution:
    def search(self, A: List[int], T: int) -> int:
        n = len(A)
        if not n: return -1
        l, r = 0, n - 1
        while l <= r:
            m = (l + r) // 2
            if A[m] == T: return m
            mid_big = A[m] >= A[0]
            target_big = T >= A[0]
            if mid_big == target_big:
                if A[m] < T:
                    l = m + 1
                else:
                    r = m - 1
            else:
                if mid_big:
                    l = m + 1
                else:
                    r = m - 1
        return -1
```

no
```python
class Solution:
    def search(self, A: List[int], T: int) -> int:
          l, r = 0, len(A) - 1

          while l <= r:
            m = (l + r) // 2

            if A[m] == T:
              return m

            elif A[l] <= A[m]:
              if A[l] <= T < A[m]:
                r = m - 1
              else:
                l = m + 1

            elif A[m] < A[r]:
              if A[m] < T <= A[r]:
                l = m + 1
              else:
                r = m - 1

          return -1
```