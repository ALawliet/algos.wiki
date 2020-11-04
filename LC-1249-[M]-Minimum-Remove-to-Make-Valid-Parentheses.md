(NOT a recursion/backtracking/DP problem but the classic stack problem!)

just find the lone opens and closes and sum them up
- invalid opens stack, invalid closes stack
- push opens, push to close if there is no open, else pop open
- return the string without those combined indices

---

```python
class Solution:
    def minRemoveToMakeValid(self, s: str) -> str:
        l, r = [], []
        
        for i in range(len(s)):
            if s[i] == '(':
                l.append(i)
            elif s[i] == ')':
                if not l:
                    r.append(i)
                else:
                    l.pop() # valid, close a pair
        
        invalids = set(l + r)

        return ''.join(s[i] for i in range(len(s)) if i not in invalids)
```