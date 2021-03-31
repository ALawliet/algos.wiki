```python
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        seen = set()
        for r in range(9):
            for c in range(9):
                cur = board[r][c]
                if cur != '.':
                    checkrow = f'{cur} found in row {r}'
                    checkcol = f'{cur} found in col {c}'
                    checkbox = f'{cur} found in box {r//3} {c//3}'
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
                   for c, curr in enumerate(row)
                   if cur != '.'
                   for x in ((cur, r), (c, cur), (r//3, c//3, cur)))
                        
```

```python
def isValidSudoku(self, board):
    seen = []
    for r, row in enumerate(board):
        for c, x in enumerate(row):
            if x != '.':
                seen += [(x,c),(r,x),(r//3,c//3,x)]
    return len(seen) == len(set(seen))
```