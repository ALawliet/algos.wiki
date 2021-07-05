intuitive? Y

(NOT a recursion/backtracking/DP problem but the classic stack problem!)

- invalid open indexes stack, invalid close indexes stack
- push opens
- on close, pop open if there is one, else push close
- combine the lone opens and closes indexes, and return the string without them

```
T: O(n)
S: O(n)
```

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
                    l.pop()     # valid, close a pair
                else:
                    r.append(i) # invalid
        
        lonely = set(l + r) # you don't really need a set but it speeds up time

        return ''.join(s[i] for i in range(len(s)) if i not in lonely)
```