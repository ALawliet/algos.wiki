single bidirectional pass

at the current number
  - store the answer to the left so far, then include it in the left
  - store the answer to the right so far, then include it in the right

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        res = [1 for _ in nums]
        left = right = 1
        for i in range(len(nums)):
            res[i] *= left ; left *= nums[i]
            res[-1-i] *= right ; right *= nums[-1-i]
        return res
```