https://www.youtube.com/watch?v=JzONv5kaPJM
https://www.youtube.com/watch?v=wWUDo2FkdMc

subgrid offset calculation
```
          v
[0 1 2][3 4 5][6 7 8]
[1    ][     ][     ]
[2    ][     ][     ]
loop 1 -> 9:
so 1st num of subgrid 2 is [3 * 0 + 0][3 * 1 + 0] = [0][3]
so 2nd num of subgrid 2 is [3 * 0 + 1][3 * 1 + 1] = [0][4]
so 3rd num of subgrid 2 is [3 * 0 + 2][3 * 1 + 2] = [0][5]
so 4th num of subgrid 2 is [3 * 0 + 1][3 * 1 + 0] = [1][3]
```

```python3
class Solution:
    def solveSudoku(self, board: List[List[str]]) -> None:
        self.helper(board)
    
    def is_valid(self, board, r, c, num):
        for i in range(9):
            # row is valid
            if board[i][c] == num: return False
            # col is valid
            if board[r][i] == num: return False
            # subgrid is valid
            if board[3 * (r // 3) + i // 3][3 * (c // 3) + i % 3] == num: return False
        return True
        
    def helper(self, board):
        for r in range(9):
            for c in range(9):
                if board[r][c] == '.':
                    for num in range(1, 9+1):
                        if self.is_valid(board, r, c, str(num)):
                            board[r][c] = str(num)
                            if self.helper(board): return True
                            board[r][c] = '.'
                    return False
        return True                        
```