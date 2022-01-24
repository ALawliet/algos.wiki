here note the final solution is not at [-1] but the max of the DP table

```python
class Solution():
    def lengthOfLIS(self, nums):
        n = len(nums)
        
        memo = [0 for i in range(n)]
        
        def maxAt(r):
            if memo[r]: return memo[r]

            res = 1
    
            for l in range(r):
                if nums[r] > nums[l]:
                    res = max(res, maxAt(l) + 1)

            memo[r] = res
            return res
        
        res = 1
        for r in range(n):
            res = max(res, maxAt(r))
        return res
```

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        if not nums: return 0
        n = len(nums)
        T = [1] * n
        for r in range(1, n):
            for l in range(r):
                if nums[r] > nums[l]:
                    T[r] = max(T[r], T[l] + 1)
        return max(T)
```

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        LIS = [1] * len(nums)
        
        for i in range(len(nums) - 1, -1, -1):
            for j in range(i + 1, len(nums)):
                if nums[i] < nums[j]:
                    LIS[i] = max(LIS[i], 1 + LIS[j])
        
        return max(LIS)
```