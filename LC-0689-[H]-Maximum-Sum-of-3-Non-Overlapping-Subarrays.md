```python
'''
 0 1 2 3 4 5 6 7
[1,2,1,2,6,7,5,1], 2
   [3] [8] [12]
max sum => indexes
max_of_1, loc_of_1 = 3, [0]
max_of_2, loc_of_2 = 11, [0,3]
max_of_3, loc_of_3 = 23, [0,3,5]
'''

class Solution:
    def maxSumOfThreeSubarrays(self, nums: List[int], k: int) -> List[int]:
        m = 3 # num windows
        
        # fast sum lookups
        window_sums = [sum(nums[:k])]
        for i in range(1, len(nums)-k+1):
            left = nums[i-1]
            right = nums[i+k-1]
            window_sums.append(window_sums[-1] - left + right)
            
        # max_of_i = max(max_of_i, sum_current_subarray_i+max_of_[i-1])
            
        # hashmap for max of up to m windows
        max_sums = defaultdict(lambda: [0, []])
        for a in range(0, len(nums)-k*m+1): # max_of_1
            for b in range(1, m+1): # max_of_2
                # a is in the index of the 1st window, + k to get the index of next 2nd window that doesn't overlap
                c = a + (b-1)*k # max_of_3, next window index to update with
                update = window_sums[c] + max_sums[b-1][0] # sum_current_subarray_i+max_of_[b-1]
                if update > max_sums[b][0]:
                    max_sums[b][0] = update
                    max_sums[b][1] = max_sums[b-1][1] + [c]

        return max_sums[m][1] # loc_of_3
```