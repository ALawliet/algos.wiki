```python
class Solution:
    def minAddToMakeValid(self, S: str) -> int:
        opens = 0
        closes = 0
        
        for p in S:
            if p == '(':
                opens += 1
            elif p == ')':
                if opens == 0:
                    closes += 1
                else:
                    opens -= 1
                
        invalids = opens + closes
        
        return invalids
```