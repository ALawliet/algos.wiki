```python
class Solution:
    def addBinaryBitManip(self, a: str, b: str) -> str:
        x = int(a, 2)
        y = int(b, 2)
        while y:
            ans = x ^ y
            carry = (x & y) << 1
            x, y = ans, carry
        return bin(x)[2:]
    
    def addBinary(self, a: str, b: str) -> str:
        n = max(len(a), len(b))
        a, b = a.zfill(n), b.zfill(n)
        
        carry = 0
        ans = []
        for i in range(n - 1, -1, -1):
            if a[i] == '1':
                carry += 1
            if b[i] == '1':
                carry += 1
                
            if carry % 2 == 1:
                ans.append('1')
            else:
                ans.append('0')
                
            carry //= 2
            
        if carry == 1:
            ans.append('1')

        ans.reverse()
        
        return ''.join(ans)
```