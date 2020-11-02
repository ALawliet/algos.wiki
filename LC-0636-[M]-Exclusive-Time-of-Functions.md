```python
class Solution:
    def exclusiveTime(self, n: int, logs: List[str]) -> List[int]:
        stack = []
        ans = [0] * n
        for log in logs:
            id, mark, time = log.split(':')
            id, time = int(id), int(time)
            if mark == 'start':
                stack.append([id, time])
            elif mark == 'end':
                old_id, old_time = stack[-1]
                stack.pop()
                consume = time - old_time + 1
                ans[old_id] += consume
                if len(stack):
                    older_id, _= stack[-1]
                    ans[older_id] -= consume
        return ans
```