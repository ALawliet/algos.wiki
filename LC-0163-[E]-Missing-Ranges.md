```python
class Solution:
    def findMissingRanges(self, nums: List[int], lower: int, upper: int) -> List[str]:
        nums = [lower-1] + nums + [upper+1]
        print(nums)
        res = []
        for a, bin zip(nums, nums[1:]):
            if a+2 == b:
                res.append(f'{a+1}')
            elif a+2 < b:
                res.append(f'{a+1}->{b-1}')
        return res
```