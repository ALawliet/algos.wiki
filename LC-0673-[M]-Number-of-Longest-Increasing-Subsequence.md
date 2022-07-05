```python
class Solution:
    def findNumberOfLIS(self, nums: List[int]) -> int:
        if not nums: return 0
        n = len(nums)
        m = 0
        dp = [1] * n
        cnt = [1] * n
        
        for r in range(n):
            for l in range(r):
                if nums[l] < nums[r]:
                    
                    if dp[r] < dp[l] + 1:
                        dp[r] = dp[l] + 1
                        cnt[r] = cnt[l]
                        
                    elif dp[r] == dp[l] + 1:
                        cnt[r] += cnt[l]
                        
            m = max(m, dp[r])                        
        return sum(c for l, c in zip(dp, cnt) if l == m)
```

```python
def findNumberOfLIS(nums):
    # dp solution, 2 arrays
    # length[i] stores the longest length ending at nums[i]
    # count[i] counts the number of paths with length length[i]

    if not nums:
        return 0

    n = len(nums)
    length = [1] * n
    count  = [1] * n

    for i in range(1, n):
        for j in range(i):
            if nums[i] > nums[j]:
                # length[i] = max(length[j]+1, length[i]) 
                # but we need to compute count also
                if length[i] == length[j]:
                    length[i] = length[j]+1
                    count[i]  = count[j]
                elif length[i] == length[j]+1:
                    count[i] += count[j]

    maxLength = max(length)
    return sum([count[i] for i in range(n) if length[i] == maxLength])
```