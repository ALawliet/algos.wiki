```python
class TicTacToe:

    def __init__(self, n: int):
        self.row = [0] * n
        self.col = [0] * n
        self.diag = 0
        self.anti_diag = 0
        self.n = n


    def move(self, row: int, col: int, player: int) -> int:
        offset = -1 if player==1 else 1
        self.row[row] += offset
        self.col[col] += offset
        if row == col:
            self.diag += offset
        if row + col == self.n - 1:
            self.anti_diag += offset
        # if self.n in [self.row[row], self.col[col], self.diag, self.anti_diag]:
        #     return 2
        # if -self.n in [self.row[row], self.col[col], self.diag, self.anti_diag]:
        #     return 1
        # return 0
        if offset * self.n in [self.row[row], self.col[col], self.diag, self.anti_diag]:
            return player
        return 0
```

```python
# Your TicTacToe object will be instantiated and called as such:
# obj = TicTacToe(n)
# param_1 = obj.move(row,col,player)

class TicTacToe(object):
    def __init__(self, n):
        self.count = Counter()
        self.n = n
        
    def move(self, row, col, player):
        for i, x in enumerate((row, col, row+col, row-col)):
            self.count[(i, x, player)] += 1
            if self.count[(i, x, player)] == self.n:
                return player
        return 0
```