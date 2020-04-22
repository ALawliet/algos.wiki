```python
class Solution:
    def jump(self, nums: List[int]) -> int:
      global_max_pos = 0
      jumps = 0
      start = 0

      while jumps < len(nums) - 1:
          level_jumps += 1
          # print('start pos', pos)
          level_size = global_max_pos

          # print('level_size', level_size)

          # i just represents checking each index 1 at a time
          # check up and inlcuding the current furthest position
          for i in range(start, level_size + 1):
              print(f'start={start} end={level_size + 1}')
              local_max_pos = i + nums[i]
              global_max_pos = max(global_max_pos, local_max_pos)
              start += 1
              print(f'i={i} level_size={level_size} local_max={local_max_pos} global_max_pos={global_max_pos}')
```