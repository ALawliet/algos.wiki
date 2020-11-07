use ord(str) - ord('0') to convert str to int with 2 pointers or stack to add from end

---

```python
class Solution:
    def addStrings(self, num1: str, num2: str) -> str:
        nums1 = list(num1)
        nums2 = list(num2)
        res, carry = [], 0
        
        while nums1 or nums2:
            top = bot = 0
            if nums1: top = ord(nums1.pop()) - ord('0')
            if nums2: bot = ord(nums2.pop()) - ord('0')
                
            carry, r = divmod(top + bot + carry, 10)
            res.append(r)
            
        if carry: res.append(carry)
            
        return ''.join(str(d) for d in res)[::-1]
```