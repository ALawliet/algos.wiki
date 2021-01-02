```python
class Solution:
    def addBinary(self, a: str, b: str) -> str:
        ans = deque()
        
        n = max(len(a), len(b))
        a = list(a.zfill(n))
        b = list(b.zfill(n))
        
        carry = 0
        
        while a or b:
            top = bot = 0
            if a.pop() == '1':
                top = 1
            if b.pop() == '1':
                bot = 1
                
            carry, value = divmod(top + bot + carry, 2)
                
            if value == 1:
                ans.appendleft('1')
            else:
                ans.appendleft('0')
            
        if carry == 1:
            ans.appendleft('1')
                    
        return ''.join(ans)
```

```python
class Solution:
    def addBinary(self, a: str, b: str) -> str:
        x = int(a, 2)
        y = int(b, 2)
        while y:
            ans = x ^ y
            carry = (x & y) << 1
            x, y = ans, carry
        return bin(x)[2:]
```