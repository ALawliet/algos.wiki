```python
class Solution:
    def smallestDistancePair(self, nums: List[int], k: int) -> int:
        # count enough pairs where distance difference is at least k
        def enough(distance):  # two pointers
            count = 0
            l = 0
            r = 0
            while l < n or r < n:
                while r < n and nums[r] - nums[l] <= distance:
                    r += 1 # move fast ptr
                count += r - l - 1 # window len
                l += 1 # move slow ptr
            return count >= k # when we have counted enough valid pairs, we can stop searching

        nums.sort()
        # leftmost binary search
        n = len(nums)
        l = 0
        r = nums[-1] # nums[-1] - nums[0], max(nums) - min(nums)
        while l < r:
            m = (l + r ) // 2
            if not enough(m):
                l = m + 1
            else:
                r = m
        return l # select kth smallest
```