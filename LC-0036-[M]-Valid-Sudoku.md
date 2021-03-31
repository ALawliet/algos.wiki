```python
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        seen = set()
        for r in range(9):
            for c in range(9):
                x = board[r][c]
                if x != '.':
                    checkrow = f'{x} found in row {r}'
                    checkcol = f'{x} found in col {c}'
                    checkbox = f'{x} found in box {r//3} {c//3}'
                    if checkrow in seen: return False
                    seen.add(checkrow)
                    if checkcol in seen: return False
                    seen.add(checkcol)
                    if checkbox in seen: return False
                    seen.add(checkbox)
        return True
```
```python
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        seen = set()
        return not any(x in seen or seen.add(x)
                   for r, row in enumerate(board)
                   for c, x in enumerate(row)
                   if x != '.'
                   for x in ((x,c),(r,x),(r//3,c//3,x)))
                        
```

```python
class Solution:
    def isValidSudoku(self, board):
        seen = []
        for r, row in enumerate(board):
            for c, x in enumerate(row):
                if x != '.':
                    seen += [(x,c),(r,x),(r//3,c//3,x)]
        return len(seen) == len(set(seen))
```