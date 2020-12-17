single bidirectional pass with 2 pointers

- mult to get the answer to the left so far, then mult the current num
- mult the answer to the right so far, then mult the current num

---

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        res = [1] * len(nums)
        l = r = 1
        for i in range(len(nums)):
            i2 = -1 - i 
            res[i]  *= l; l *= nums[i]
            res[i2] *= r; r *= nums[i2]
        return res
```