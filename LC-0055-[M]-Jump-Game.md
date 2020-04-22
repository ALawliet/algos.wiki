loop through each index while tracking the furthest position we can jump so far from those indexes, bail early if we get to a index that exceeds the furthest position we were previously able to jump to

```python
class Solution:
    def canJump(self, nums: List[int]) -> bool:
        global_max_pos = 0

        for i in range(len(nums)):
            if i > global_max_pos: return False
            local_max_pos = i + nums[i]
            global_max_pos = max(global_max_pos, local_max_pos)

        return True
```