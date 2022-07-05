here note the final solution is not at [-1] but the max of the DP table

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:        
        @cache
        def dp(r):
            res = 1
            for l in range(r):
                if nums[r] > nums[l]:
                    res = max(res, dp(l) + 1)
            return res
        
        n = len(nums)
        res = 1
        for r in range(n):
            res = max(res, dp(r))
        return res
```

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

```python
# O(nlogn) solution with binary search
def lengthOfLIS(self, nums):

        def binarySearch(sub, val):
            lo, hi = 0, len(sub)-1
            while(lo <= hi):
                mid = lo + (hi - lo)//2
                if sub[mid] < val:
                    lo = mid + 1
                elif val < sub[mid]:
                    hi = mid - 1
                else:
                    return mid
            return lo
        
        sub = []
        for val in nums:
            pos = binarySearch(sub, val)
            if pos == len(sub):
                sub.append(val)
            else:
                sub[pos] = val
        return len(sub)
```