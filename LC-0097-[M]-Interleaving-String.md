```python
class Solution:
    def isInterleave(self, s1: str, s2: str, s3: str) -> bool:
        if (len(s1) + len(s2)) != len(s3):
            return False

        ROWS = len(s2)
        COLS = len(s1)

        T = [ [0 for c in range(COLS + 1)] for r in range(ROWS + 1) ]
        
        T[0][0] = 1

        for r in range(1, ROWS + 1):
          if s2[r-1] == s3[r-1] and T[r-1][0] == 1:
            T[r][0] = 1

        for c in range(1, COLS + 1):
          if s1[c-1] == s3[c-1] and T[0][c-1] == 1:
            T[0][c] = 1

        for r in range(1, ROWS + 1):
          for c in range(1, COLS + 1):
            rc = r + c # diag
            if (s2[r-1] == s3[rc-1] and T[r-1][c] == 1) or (s1[c-1] == s3[rc-1] and T[r][c-1] == 1):
              T[r][c] = 1

        return T[-1][-1]
```