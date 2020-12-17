the classic K elements problem
- use max heap, so -priority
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

```python
def distance(point):
    x, y = point
    return x**2 + y**2

class Solution:
    def kClosest(self, points, K):
        n = len(points)
        self.quicksort(points, 0, n-1, K)
        return points[:K]
    
    def quicksort(self, A, l, r, T):
        if l < r:
            p = self.partition(A, l, r)
            if p == T:
                return
            elif p < T:
                self.quicksort(A, p+1, r, T)
            elif p > T:
                self.quicksort(A, l, p-1, T)
            
    def partition(self, A, l, r):
        pivot = A[r]
        i = l
        for j in range(l, r):
            if distance(A[j]) <= distance(pivot):
                A.swap(i, j)
                i += 1
        A.swap(i, r)
        return i
```