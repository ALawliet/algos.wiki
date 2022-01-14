```python
class Solution:
    def dailyTemperatures(self, T):
        ans = [0] * len(T)
        stack = []
        for i, x in enumerate(T):
          while stack and T[stack[-1]] < x:
            unmatched_i = stack.pop()
            ans[unmatched_i] = i - unmatched_i
          stack.append(i)
        return ans
```