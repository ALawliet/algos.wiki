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
        Q = PriorityQueue(K+1)
        for point in points:
            x, y = point
            Q.put( (-distance(x, y), point) ) # (priority, data)
            if Q.qsize() > K:
                Q.get()
        return map(lambda x: x[1], Q.queue)
                  
        
            
        
```