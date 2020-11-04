single bidirectional pass with 2 pointers

- calculate the answer to the left so far, then include the current num
- calculate the answer to the right so far, then include the current num

---

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        res = [1 for _ in nums]
        l = r = 1
        for i in range(len(nums)):
            res[i] *= l; l *= nums[i]
            res[-1-i] *= r; r *= nums[-1-i]
        return res
```