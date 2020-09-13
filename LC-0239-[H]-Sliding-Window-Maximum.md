https://youtu.be/ShbRCjvB_yQ

- keep the max at the front of the deque by popping the right
- we store the index instead of value in the deque so we can move the left of the window

```python
class Solution:
    def maxSlidingWindow(self, nums: List[int], k: int) -> List[int]:
        d = deque()
        res = []
        for r, x in enumerate(nums):
            while d and x > nums[d[-1]]:
                d.pop()
            d.append(r)
            l = r - k + 1
            if d[0] < l:
                d.popleft()
            if r >= k - 1:
                res.append(nums[d[0]])
        return res
```