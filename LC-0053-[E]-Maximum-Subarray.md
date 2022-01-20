greedy / optimized without DP, S: O(1)
```python
class Solution:
    def maxSubArray(self, nums):
        cumsum = 0 
        res = float('-inf') 
        for x in nums: 
            cumsum = max(cumsum + x, x)
            res = max(res, cumsum)
        return res 
```

DP, S: O(n)
```python
class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
        n = len(nums)
        T = [0] * n
        T[0] = nums[0]
        res = nums[0]
        for i in range(1, n):
            # T[i] = nums[i] + (T[i-1] if T[i-1] > 0 else 0)
            T[i] = max(T[i-1] + nums[i], nums[i]);
            res = max(res, T[i])
        return res
```
