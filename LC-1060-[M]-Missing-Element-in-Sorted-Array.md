```python
class Solution:
    def missingElement(self, nums: List[int], k: int) -> int:
        # how many numbers missing until i        
        missing = [(nums[i] - nums[0] - i) for i in range(len(nums))]
        print(missing)
        
        n = len(nums)
        
        # k > last missing count so the missing numbers are created at the end
        if k > missing[-1]:
            return nums[-1] + k - missing[-1]
        
        # leftmost binary search
        l = bisect.bisect_left(missing, k)
                
        # similar to return above but based on l (-1 because k is not 0-indexed)
        return nums[l-1] + k - missing[l-1]
```

```python
l = bisect.bisect_left(missing, k)

l, r = 0, n - 1
while l < r:
    m = (l + r) // 2
            
    if missing[m] < k:
        l = m + 1
    else:
        r = m
```

