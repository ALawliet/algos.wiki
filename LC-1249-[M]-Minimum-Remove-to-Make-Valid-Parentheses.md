(NOT a recursion/backtracking/DP problem but the classic stack problem!)

just find the lone open and close indexes and return the string without them
- invalid opens stack, invalid closes stack
- push opens, push to close if there is no open, else pop open

---

```python
class Solution:
    def minRemoveToMakeValid(self, s: str) -> str:
        l, r = [], []
        
        for i in range(len(s)):
            if s[i] == '(':
                l.append(i)
            elif s[i] == ')':
                if l:
                    l.pop() # valid, close a pair
                else:
                    r.append(i) # invalid
        
        lonely = set(l + r)

        return ''.join(s[i] for i in range(len(s)) if i not in lonely)
```