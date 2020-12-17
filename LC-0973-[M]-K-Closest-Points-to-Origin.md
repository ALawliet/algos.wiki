the classic K elements problem
```
max heap O(nlogk), O(k): pop largest => smallest remain
quickselect O(n) average-case, O(n^2) worst-case
```

---

```python
from queue import PriorityQueue

def distance(x, y):
    return x**2 + y**2 

class Solution:
    def kClosest(self, points: List[List[int]], K: int) -> List[List[int]]:
        maxH = PriorityQueue(K+1)
        for point in points:
            x, y = point
            priority = distance(x, y)
            maxH.put( (-priority, point) )
            if maxH.qsize() > K: maxH.get()
        return list(map(lambda priority_data: priority_data[1], maxH.queue))
```