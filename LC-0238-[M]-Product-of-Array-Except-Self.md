single bidirectional pass with 2 pointers

- array of 1s to hold product
- single bidirectional pass with 2 pointers i => l, j = -1-i => r
- mult to get the answer to the left so far, then mult the current num
- mult the answer to the right so far, then mult the current num

```
T: O(n)
T: O(1)
```

---

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        res = [1] * len(nums)
        l = r = 1
        for i in range(len(nums)):
            j = -1-i 
            res[i] *= l; l *= nums[i]
            res[j] *= r; r *= nums[j]
        return res
```