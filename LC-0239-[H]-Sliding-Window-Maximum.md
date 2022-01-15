https://youtu.be/ShbRCjvB_yQ

- keep the max at the front of the deque by popping the right
- we store the index instead of value in the deque so we can move the left of the window

```python
class Solution:
    def maxSlidingWindow(self, nums: List[int], k: int) -> List[int]:
        ideq = deque()
        res = []

        for r, x in enumerate(nums):
            while ideq and x > nums[ideq[-1]]:
                ideq.pop()
            ideq.append(r)

            l = r - k + 1
            if ideq[0] < l:
                ideq.popleft()

            if r >= k - 1:
                res.append(nums[ideq[0]])

        return res
```