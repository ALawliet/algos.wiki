```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        res = sum_sofar = 0
        
        sum_to_count = defaultdict(int)
        sum_to_count[0] = 1
        
        for i in nums:
            sum_sofar += i
            res += sum_to_count[sum_sofar-k]
            sum_to_count[sum_sofar] = sum_to_count[sum_sofar] + 1
            
        return res
```