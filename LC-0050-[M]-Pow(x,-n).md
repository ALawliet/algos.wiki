3 cases
- negative = 1/x, -n
- positive even = A * A = x^n
- positive odd = A * A * x = x^n-1*x = x^n

```python
class Solution:
    def myPow(self, x: float, n: int) -> float:
        if n == 0: return 1
        if n < 0:
            # negative
            return self.myPow(1/x, -n)
        else:
            # positive
            A = self.myPow(x, n // 2)
            if n % 2 == 0:
                # even
                return A * A # = x^n
            else:
                # odd 
                return A * A * x # = x^n-1 * x = x^n
```