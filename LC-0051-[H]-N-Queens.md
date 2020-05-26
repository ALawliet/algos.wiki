https://www.youtube.com/watch?v=wGbuCyNpxIg

`cols` represents the placements of queens in those columns, so we cannot have another queen in the same column

if we are at `r,c` then choosing a next `p,q` where `p+q=r+c` or `p-q=r-c` is invalid, so we can use this to check diagonals

```python
class Solution:
    def solveNQueens(self, n):
        def helper(cols, rc_sum, rc_dif):
            r = len(cols)
            if r == n:
                result.append(cols)
            else:
                for c in range(n):
                    if c not in cols and r+c not in rc_sum and r-c not in rc_dif: 
                        helper(cols+[c], rc_sum+[r+c], rc_dif+[r-c])  
            
        result = []
        helper([],[],[])
        return [ ["."*i + "Q" + "."*(n-i-1) for i in sol] for sol in result]
```