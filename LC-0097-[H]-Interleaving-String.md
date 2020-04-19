```python
class Solution:
    def isInterleave(self, s1: str, s2: str, s3: str) -> bool:
        rows = len(s2)
        cols = len(s1)

        T = [ [0 for c in range(cols + 1)] for r in range(rows + 1) ]

        if len(s1) + len(s2) != len(s3):
            return False
        
        T[0][0] = 1

        for r in range(1, rows + 1):
          if s2[r-1] == s3[r-1] and T[r-1][0] == 1:
            T[r][0] = 1

        for c in range(1, cols + 1):
          if s1[c-1] == s3[c-1] and T[0][c-1] == 1:
            T[0][c] = 1

        for r in range(1, rows + 1):
          for c in range(1, cols + 1):
            i = r + c
            if (s2[r-1] == s3[r+c-1] and T[r-1][c] == 1) or (s1[c-1] == s3[i-1] and T[r][c-1] == 1):
              T[r][c] = 1

        return bool(T[-1][-1])
```