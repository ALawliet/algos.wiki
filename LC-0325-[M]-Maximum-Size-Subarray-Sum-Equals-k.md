```python
class Solution:
    def maxSubArrayLen(self, nums, k):
        ans, acc = 0, 0               # answer and the accumulative value of nums
        sum_to_i = {0:-1}                 #key is acc value, and value is the index
        for i in range(len(nums)):
            sum += nums[i]
            if sum not in sum_to_i :
                sum_to_i[sum] = i 
            if sum-k in sum_to_i:
                ans = max(ans, i-sum_to_i[sum-k])
        return ans
```