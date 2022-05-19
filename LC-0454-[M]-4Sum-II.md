```python
class Solution:
    def fourSumCount(self, nums1: List[int], nums2: List[int], nums3: List[int], nums4: List[int]) -> int:
            n = len(nums1)
            sum_to_freq = defaultdict(int) # sum => freq
            count = 0
            
            # O(n^2)
            for i in range(n):
                for j in range(n):
                    pos_two_sum = nums1[i] + nums2[j]
                    sum_to_freq[pos_two_sum] += 1
                        
            for k in range(n):
                for l in range(n):
                    neg_two_sum = 0 - (nums3[k] + nums4[l])
                    # they can sum to 0
                    count += sum_to_freq[neg_two_sum]

            return count
```