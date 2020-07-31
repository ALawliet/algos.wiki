the classic Kth problem
- max heap O(nlogk): pop largest => smallest remain
- quickselect O(n^2) but O(n) average

```python
from queue import PriorityQueue

def distance(x, y):
    return x**2 + y**2

class Solution:
    def kClosest(self, points: List[List[int]], K: int) -> List[List[int]]:
        res = []
        q = PriorityQueue(K+1)
        for point in points:
            x, y = point
            q.put( (-distance(x, y), point) ) # (priority, data)
            if q.qsize() > K:
                q.get()
        return list(map(lambda x: x[1], list(q.queue)))
                  
        
            
        
```