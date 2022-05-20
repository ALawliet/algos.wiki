we use buckets and a special formula for the index so that so that we can disregard the values in each bucket against each other

so the candidates are only between adjacent buckets, the min of one and the max of its previous

```
for people reading this, maybe this would help understanding how it works: basically we argue that the largest gap can not be smaller than (max-min)/(N-1), so if we make the buckets smaller than this number, any gaps within the same bucket is not the amount we are looking for, so we are safe to look only for the inter-bucket gaps.

so making the buckets smaller doesn't affect the correctness. for safety we might just as well use (max-min)/2N
```

```
I'd also like to think of it as an average, (hi - lo)/(n - 1) gives the average of each gap and the max diff must >= the average like [@DBabichev](https://leetcode.com/DBabichev) mentioned in the post, they can't all be lower than the average.
```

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