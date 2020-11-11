- check valid by counting parens
- BFS backtracking to generate next level that consists of nodes with a parens removed with a set to prevent duplicates
- return the answer when we have a level that has a valid node (cause it is the minimum to remove that will also contain the rest of the valid nodes)
---

```python
# T: O(n * 2^n)
class Solution:
    def removeInvalidParentheses(self, s):
        def isValid(s):
            count = 0
            for p in s:
                if p == '(':
                    count += 1
                elif p == ')':
                    count -= 1
                if count < 0: return False
            return count == 0

        valid = []
        Q = {s} # level
        while not valid:
            valid = list(filter(isValid, Q))
            if valid: return valid
            Q = {s[:i] + s[i+1:] for s in Q for i in range(len(s))} # next level if we removed 1
```

```python
class Solution:
    def removeInvalidParentheses(self, s):
        def isValid(s):
            count = 0
            for p in s:
                if p == '(':
                    count += 1
                elif p == ')':
                    count -= 1
                    if count < 0: return False
            return count == 0

        valid = []
        level = {s}
        while not valid:
            for s in level:
                if isValid(s):
                    valid.append(s)
            if valid: return valid
            nextlevel = set()
            for s in level:
                for i in range(len(s)):
                    nextlevel.add(s[:i] + s[i+1:])
            level = nextlevel
```

![](https://jelly-yu.gitbooks.io/technical/content/leetcode/SharedImage.png)