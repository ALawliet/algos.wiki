```
For each pivot point, figure out the the difference between left and right sums, and count each difference in a hash map right.

If we do not change anything, our answer will be the count of zero differences.

Now, what happens if we change num[i] to k?

All differences to the left of i will increase by nums[i] - k.
All differences starting from i will decrease by nums[i] - k.
Now, we go left-to-right, move differences from right to left, and track max partitions if we change the current number.
```

```python
class Solution:
    def waysToPartition(self, nums: List[int], k: int) -> int:
        presum = list(accumulate(nums))
        rightCnt = Counter()
        leftCnt = Counter()
        
        n = len(nums)
        
        # 1st pass we need at least 2 numbers to split pivot, so we iterate 1->n, and use [i-1], to set rightCnt
        for i in range(1, n):
            prefixsums = presum[i-1] # check
            suffixsums = presum[-1] - prefixsums
            diff = prefixsums - suffixsums
            
            rightCnt[diff] += 1 # check
            
        # if don't change any num
        max_partitions = rightCnt[0]
        
        # 2nd pass we try changing every i to k, so we iterate 0->n, and use [i], to set both Cnt
        for i in range(0, n):
        
            # all sums on the right increase by d, so needs -d to zero it back out
            # all sums on the left need d more to equal the right
            d = k - nums[i]
            max_partitions = max(max_partitions, leftCnt[d] + rightCnt[-d])
            
            prefixsums = presum[i] # check
            suffixsums = presum[-1] - prefixsums
            diff = prefixsums - suffixsums
            
            # move right into left
            rightCnt[diff] -= 1 # check
            leftCnt[diff] += 1
            
        return max_partitions
```