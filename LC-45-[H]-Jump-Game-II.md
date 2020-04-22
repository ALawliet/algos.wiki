```python
class Solution:
    def jump(self, nums: List[int]) -> int:
        pos = 0
        jumps = 0
        start = 0

        while pos < len(nums) - 1:            
            level_size = pos

            jumps += 1

            for i in range(start, level_size + 1):
                pos = max(pos, i + nums[i])
                start += 1
                
        return jumps