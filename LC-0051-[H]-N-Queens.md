https://www.youtube.com/watch?v=wGbuCyNpxIg

```python
class Solution:
    def solveNQueens(self, n):
        def DFS(cols, rc_sum, rc_dif):
            r = len(cols)
            if r == n:
                result.append(cols)
            else:
                for c in range(n):
                    if c not in cols and r+c not in rc_sum and r-c not in rc_dif: 
                        DFS(cols+[c], rc_sum+[r+c], rc_dif+[r-c])  
            
        result = []
        DFS([],[],[])
        return [ ["."*i + "Q" + "."*(n-i-1) for i in sol] for sol in result]
```