the classic K elements problem
- use a max heap, so -priority
- can use simplified distance formula cause ^2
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
            item = (-priority, point)
            maxH.put(item)
            if maxH.qsize() > K:
                maxH.get()
        return list(map(lambda item: item[1], maxH.queue))
```