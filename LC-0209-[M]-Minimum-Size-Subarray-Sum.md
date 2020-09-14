```python
class Solution:
    def minSubArrayLen(self, s: int, nums: List[int]) -> int:
        window_sum = 0
        min_len = float('inf')
        l = 0
        for r in range(len(nums)):
            window_sum += nums[r]
            while window_sum >= s:
                min_len = min(min_len, r - l + 1)
                window_sum -= nums[l]
                l += 1
        return min_len if min_len != float('inf') else 0
```