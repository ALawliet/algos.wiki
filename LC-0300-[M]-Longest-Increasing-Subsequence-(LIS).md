```python
class Solution():
    def lengthOfLIS(self, nums):
        n = len(nums)
        
        memo = [0 for i in range(n)]
        
        def helper(r):
            if memo[r]: return memo[r]

            res = 1
    
            for l in range(r):
                if nums[r] > nums[l]:
                    res = max(res, helper(l) + 1)

            memo[r] = res
            return res
        
        res = 1
        for r in range(n):
            res = max(res, helper(r))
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