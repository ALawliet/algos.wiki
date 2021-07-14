(NOT a recursion/backtracking problem but a hashmap!)
- the TRICK is if cumsum(j)-cumsum(i)=k, then there is a difference of k from i to j, so if we previously found key: cumsum(i,j)-k, then there were value: # of cumsum subarrays = k up to j
- so store a hash table of cumsum to frequency that cumsum occurred
- append cumsum-k frequency to result if we find it in the hashmap and update cumsum frequency along the way

```
T: O(n)
S: O(n)
```
---

```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        res = 0
        cumsum = 0
        
        cumsum_to_freq = defaultdict(int)
        cumsum_to_freq[0] = 1
        
        for num in nums:
            cumsum += num
            res += cumsum_to_freq[cumsum-k]
            cumsum_to_freq[cumsum] += 1
            
        return res
```