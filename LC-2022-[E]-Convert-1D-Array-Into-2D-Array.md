```python
class Solution:
    def construct2DArray(self, original: List[int], m: int, n: int) -> List[List[int]]:
        if m * n != len(original):
            return []
        
        ROWS = m
        COLS = n
        res = deque()
        
        for r in range(ROWS):
            row = deque()
            for c in range(COLS):
                row.appendleft(original.pop())
            res.appendleft(row)
        
        return res
```

```python
class Solution:
    def construct2DArray(self, original: List[int], m: int, n: int) -> List[List[int]]:
        ans = []
        if len(original) == m*n: 
            for i in range(0, len(original), n): 
                ans.append(original[i:i+n])
        return ans 
```