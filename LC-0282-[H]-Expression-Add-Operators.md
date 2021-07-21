- "try everything" -> backtracking
- 4 branches at each level for each operation
- multiplication case needs to track the prev result and undo it due to order of operations
```
10 + 2 * 4 = (10 + 2) * 4 = 48 (wrong)
10 + 2 * 4 = (10 + 2 - +2) + (2 * 4) = 18 (right)
```
- make sure to exclude leading 0s
```
valid answers:
"105", 5 -> ["1*0+5","10-5"]
"00", 0 -> ["0+0", "0-0", "0*0"]

but with leading zeros we will have:
"105", 5 -> ["1*0+5","10-5", "1*05"]
"00", 0 -> ["0+0", "0-0", "0*0", "00"]
```

---

```python
class Solution:
    def addOperators(self, num: str, target: int) -> List[str]:
        def helper(path, idx, soFar, prev_op):
            if idx == len(num):
                if target == soFar:
                    res.append(path)
            else:
                for i in range(idx, len(num)): # don't restart from 0, start from the progressed idx
                    cur = num[idx:i+1] # check 2 digit numbers e.g. '1' vs. '10'
                    
                    if num[idx] == '0' and len(cur) >= 2: break # exclude paths with leading 0 e.g. '+05'

                    if idx == 0: # first number just put it down
                        op = int(cur) ;                 helper(f'{cur}', i+1, op, op)
                    else:
                        op = +int(cur) ;                helper(f'{path}+{cur}', i+1, soFar + op, op)
                        op = -int(cur) ;                helper(f'{path}-{cur}', i+1, soFar + op, op)
                        op = int(prev_op) * int(cur) ;  helper(f'{path}*{cur}', i+1, (soFar - prev_op) + op, op)
                
        res = []
        helper('', 0, 0, 0)
        return res
```