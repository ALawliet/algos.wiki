the trick is that the product at index i is the product of everything to the left * everything to the right

- array of 1s to hold product answer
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
        lp = rp = 1
        for l in range(len(nums)):
            r = -1-l
            res[l] *= lp ; lp *= nums[l]
            res[r] *= rp ; rp *= nums[r]
        return res
```

```python
class Solution:
    def productExceptSelf(self, nums):
        n = len(nums)
        res = []

        p = 1
        # first loop: get product before the element
        for i in range(n):
            res.append(p)
            p *= nums[i]

        p = 1
        # second loop: get product after the element and multiply by product before the element
        for i in range(n-1,-1,-1):
            res[i] *= p
            p *= nums[i]

        return res
```