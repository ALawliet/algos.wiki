```
rightmost = while not, ptr--
non-increasing = descending
```

```python
class Solution:
    def nextPermutation(self, nums: List[int]) -> None:
        """
        Do not return anything, modify nums in-place instead.
        """
        n = len(nums)
        i = j = n - 1

        # 1. Find longest non-increasing (descending) suffix from right
        while i > 0 and not nums[i-1] < nums[i]:
            i -= 1

        # all nums are already in descending order, finish early
        if i == 0:
            nums.reverse()
            return

        # 2. Identify pivot = the furthest ascending position from left or 1 behind the suffix
        p = i - 1

        # 3. Find rightmost successor (ascending) to pivot in the suffix
        while not nums[j] > nums[p]:
            j -= 1

        # 4. Swap with pivot
        nums.swap(j, p)

        l, r = p + 1, n - 1
        # 5. Reverse the suffix
        while l < r:
            nums.swap(l, r)
            l += 1 ; r -= 1
```

![](https://www.nayuki.io/res/next-lexicographical-permutation-algorithm/next-permutation-algorithm.svg)