(NOT a recursion/backtracking problem but a hashmap!)
- the TRICK is we can count a way to make k if we were previously able to find sum-k
- so store a hashmap of sum to count
- collect result if we find sum-k and update hashmap with counts along the way

---

```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        res = soFar = 0
        
        sum_to_count = defaultdict(int)
        sum_to_count[0] = 1
        
        for num in nums:
            soFar += num
            res += sum_to_count[soFar-k]
            sum_to_count[soFar] += 1
            
        return res
```