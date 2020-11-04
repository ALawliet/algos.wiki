single bidirectional pass with 2 pointers

- mult to get the answer to the left so far, then mult the current num
- mult the answer to the right so far, then mult the current num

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