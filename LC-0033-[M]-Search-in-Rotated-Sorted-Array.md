https://www.youtube.com/watch?v=84a8fQp5hJA&ab_channel=Errichto

find the first T greater than x
```python
        T T T T F F F
nums = [4,5,6,7,0,1,2]
```
the idea is to compare m with the first element to see if we are in the bigger or smaller half, find the correct half, then search that half

yes
```python
class Solution:
    def search(self, A: List[int], T: int) -> int:
        n = len(A)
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