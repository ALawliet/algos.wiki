prereq: [Fibonacci Number](https://github.com/codewithsenpai/algos/wiki/LC-509-%5BE%5D-Fibonacci-Number)
***

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        if n == 1: return 1
    
        T = [0 for i in range(n)]
        T[0] = 1
        T[1] = 2
    
        for i in range(2, n):
            T[i] += T[i-1]
            T[i] += T[i-2]
        
        return T[-1]
```