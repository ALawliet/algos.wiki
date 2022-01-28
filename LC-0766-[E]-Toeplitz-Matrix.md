```
A matrix is Toeplitz if every diagonal from top-left to bottom-right has the same elements.
```

```python
class Solution:
    def isToeplitzMatrix(self, matrix: List[List[int]]) -> bool:
        n_rows = len(matrix)
        n_cols = len(matrix[0])
        
        for r in range(n_rows):
            for c in range(n_cols):
                nr = r + 1
                nc = c + 1
                if 0 <= nr < n_rows and 0 <= nc < n_cols:
                    if matrix[nr][nc] != matrix[r][c]:
                        return False
                    
        return True
```