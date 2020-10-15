```python
class Solution:
    def numTrees(self, n: int) -> int:
      return self.helper({}, n)

    def helper(self, memo, n):
      if n in memo: return memo[n]
      if n <= 1: return 1
      count = 0
      for i in range(1, n+1):
        countLeftSubtrees = self.helper(memo, i - 1)
        countRightSubtrees = self.helper(memo, n - i)
        count += (countLeftSubtrees * countRightSubtrees)
      memo[n] = count
      return count
```