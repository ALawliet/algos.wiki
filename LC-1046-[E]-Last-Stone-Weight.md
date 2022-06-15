```python
from queue import PriorityQueue

class Solution:
    def lastStoneWeight(self, stones: List[int]) -> int:
        max_heap = PriorityQueue()
        for stone in stones:
            max_heap.put(-stone)
        
        while max_heap.qsize() > 1:
            first = -max_heap.get()
            second = -max_heap.get()
            if first > second:
                smashed = first - second
                max_heap.put(-smashed)
                
        max_heap.put(0)
            
        return abs(max_heap.queue[0])
```