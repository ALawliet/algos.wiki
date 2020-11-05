```python
class Solution:
    def nextPermutation(self, nums: List[int]) -> None:
        """
        Do not return anything, modify nums in-place instead.
        """
        i = j = len(nums) - 1

        # 1. Find longest non-increasing suffix from right
        while i > 0 and nums[i-1] >= nums[i]:
            i -= 1

        # all nums are already in descending order, finish early
        if i == 0:
            nums.reverse()
            return

        # 2. Identify pivot = the last ascending position from left
        p = i - 1

        # 3. Find rightmost successor to pivot in the suffix
        while nums[j] <= nums[p]:
            j -= 1

        # 4. Swap with pivot
        nums[j], nums[p] = nums[p], nums[j]

        l, r = p + 1, len(nums) - 1
        # 5. Reverse the suffix
        while l < r:
            nums[l], nums[r] = nums[r], nums[l]
            l += 1 ; r -= 1
```

![](https://www.nayuki.io/res/next-lexicographical-permutation-algorithm/next-permutation-algorithm.svg)