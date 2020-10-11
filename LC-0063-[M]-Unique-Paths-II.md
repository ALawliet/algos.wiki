prereq: [unique paths 1](https://github.com/codewithsenpai/algos/wiki/LC-0062-%5BM%5D-Unique-Paths)
***

just like Unique Paths 1 but with the case that the num paths of an obstacle cell is 0

for the forward solution we prefill with the previous cell instead of just assuming 1 like Unique Paths I because there are obstacles that 0 out that current cell and the cells that come after:
```
ans no obs:  [6,3,1]
             [3,2,1]
             [1,1,1]

obs grid:    [0,0,0]
             [0,1,0]
             [0,0,0]

ans w/ obs:  [2,1,1]
             [1,0,1]
             [1,1,1]
```

```python
class Solution:
    def uniquePathsWithObstacles(self, obstacleGrid: List[List[int]]) -> int:
        rows = len(obstacleGrid)
        cols = len(obstacleGrid[0])
        
        T = [ [0 for c in range(cols)] for r in range(rows) ]
        
        if obstacleGrid[0][0] != 1: #
            T[0][0] = 1
        for r in range(1, rows):
            if obstacleGrid[r][0] != 1: #
                T[r][0] = T[r-1][0] #
        for c in range(1, cols):
            if obstacleGrid[0][c] != 1: #
                T[0][c] = T[0][c-1] #
            
        for r in range(1, rows):
            for c in range(1, cols):
                if obstacleGrid[r][c] != 1: #
                    T[r][c] = T[r][c-1] + T[r-1][c]
                
        return T[-1][-1]
    
    def backwardsPadding(self, obstacleGrid: List[List[int]]) -> int:
            rows = len(obstacleGrid)
            cols = len(obstacleGrid[0])

            T = [ [0 for c in range(cols + 1)] for r in range(rows + 1) ]

            if obstacleGrid[rows-1][cols-1] != 1: #
                T[rows-1][cols-1] = 1

            for r in range(rows - 1, -1, -1):
                for c in range(cols - 1, -1, -1):
                    if obstacleGrid[r][c] != 1: #
                        T[r][c] += T[r+1][c] + T[r][c+1]

            return T[0][0]
```
```
T/S: O(num rows * num cols)
```