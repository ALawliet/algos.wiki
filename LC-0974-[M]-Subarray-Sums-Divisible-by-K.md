```python
class Solution:
    def subarraysDivByK(self, nums: List[int], k: int) -> int:
        prefixsum = 0
        ans = 0
        d = {0:1} # prefix sum to freq
        
        for num in nums:
            prefixsum += num
            key = prefixsum % k
            
            if key in d:
                ans += d[key]
                d[key] += 1
            else:
                d[key] = 1
        
        return ans 
```