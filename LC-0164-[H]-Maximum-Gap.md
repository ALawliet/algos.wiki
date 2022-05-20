we use buckets and a special formula for the index so that so that we can disregard the values in each bucket against each other

so the candidates are only between adjacent buckets, the min of one and the max of its previous

```python
class Solution:
    def maximumGap(self, nums: List[int]) -> int:
        lo = min(nums)
        hi = max(nums)
        n = len(nums)
        
        if n <= 2 or hi == lo: return hi - lo # edge case
        
        buckets = defaultdict(list)
        
        for x in nums:
            i = n - 2 if x == hi else (x - lo) * (n-1) // (hi - lo) # bucket formula, pidgeonhole principle
            buckets[i].append(x)
            
        cands = [ [min(buckets[i]), max(buckets[i])] for i in range(n-1) if buckets[i]] # min, max of each bucket
        return max(next[0] - prev[1] for prev, next in zip(cands, cands[1:]))
```