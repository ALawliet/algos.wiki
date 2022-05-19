```python
class Solution:
    def countAndSay(self, n):
        s = '1'
        for _ in range(n-1):
            cur = s[0]
            group = ''
            count = 0
            for x in s:
                if x == cur: # combo
                    count += 1
                else: # next char
                    group += str(count) + cur
                    cur = x
                    count = 1
            group += str(count) + cur
            s = group
        return s
```