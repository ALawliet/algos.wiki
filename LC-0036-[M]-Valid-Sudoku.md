```python
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        seen = set()
        for r in range(9):
            for c in range(9):
                curr = board[r][c]
                if curr != '.':
                    checkrow = f'{curr} found in row {r}'
                    checkcol = f'{curr} found in col {c}'
                    checkbox = f'{curr} found in box {r//3} {c//3}'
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
                   for i, row in enumerate(board)
                   for j, curr in enumerate(row)
                   if curr != '.'
                   for x in ((curr, i), (j, curr), (i//3, j//3, curr)))
                        
```