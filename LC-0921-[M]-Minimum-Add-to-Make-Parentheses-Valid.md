same algo as minimum remove to make parens valid except no need to translate the string, just count it

```python
class Solution:
    def minAddToMakeValid(self, s: str) -> int:
        l = 0
        r = 0
        
        for i, x in enumerate(s):
            if x == '(':
                l += 1
            elif x == ')':
                if l:
                    l -= 1
                else:
                    r += 1
        
        lonely = l + r
        
        return lonely
```