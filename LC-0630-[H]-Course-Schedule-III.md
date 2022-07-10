```python
class Solution:
    def scheduleCourse(self, A):
        max_heap = []
        start = 0
        
        for t, end in sorted(A, key=lambda t_end: t_end[1]):
            start += t
            heappush(max_heap, -t)
            while start > end:
                start += heappop(max_heap)
        return len(max_heap)
```