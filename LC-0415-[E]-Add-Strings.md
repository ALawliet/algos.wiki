- use ord('digit') - ord('0') to convert str to int
- use 2 pointers or pop off a stack to add from the ends while nums1 or nums2
- start with 0 and compute (top + bot + carry) value (% 10) before carry (// 10)
- add leftover carry at the end if any for last digit
- reverse result at end [::-1] or deque.appendleft() to get correct order

```
T: O(max(n1+n2))
S: O(max(n1+n2))
```

---

```python
class Solution:
    def addStrings(self, num1: str, num2: str) -> str:
        res = deque()

        nums1 = list(num1)
        nums2 = list(num2)
        
        carry = 0
        
        while nums1 or nums2:
            top = bot = 0
            if nums1:
                top = ord(nums1.pop()) - ord('0')
            if nums2:
                bot = ord(nums2.pop()) - ord('0')
                
            # carry, value = divmod(top + bot + carry, 10)
            value = (top + bot + carry) % 10 # must come first
            carry = (top + bot + carry) // 10
            
            res.appendleft(value)
            
        if carry: res.appendleft(carry)
            
        return ''.join(str(d) for d in res)
```