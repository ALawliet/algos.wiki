the classic Kth problem
- max heap O(nlogk): pop largest => smallest remain
- quickselect O(n^2) but O(n) average

```python
from queue import PriorityQueue

class Solution:
    def kClosest(self, points: List[List[int]], K: int) -> List[List[int]]:
        res = []
        q = PriorityQueue(K+1)
        for point in points:
            q.put( (-(point[0]**2+point[1]**2), point) ) # (priority, data)
            while q.qsize() > K:
                q.get()
        i = 0
        while i < K:
            res += [q.get()[1]]
            i += 1
        return(res)
                  
        
            
        
```