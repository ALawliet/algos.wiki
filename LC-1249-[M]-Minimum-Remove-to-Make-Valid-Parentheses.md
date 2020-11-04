(NOT a recursion/backtracking/DP problem but the classic stack problem!)
- invalid opens stack, invalid closes stack
- push opens, push to close if there is no open, else pop open
- return the string without those combined indices

---

```python
class Solution:
    def minRemoveToMakeValid(self, s: str) -> str:
        opens, closes = [], []
        
        for i in range(len(s)):
            if s[i] == '(':
                opens.append(i)
            elif s[i] == ')':
                if len(opens) == 0:
                    closes.append(i)
                else:
                    # valid
                    opens.pop()        
        
        invalids = set(opens + closes)

        return ''.join(s[i] for i in range(len(s)) if i not in invalids)
```