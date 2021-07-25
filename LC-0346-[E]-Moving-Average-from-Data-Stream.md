```python
class MovingAverage(object):

    def __init__(self, size):
        self.queue = deque()
        self.wsize = size
        self.cursum = 0

    def next(self, val):
        self.cursum += val
        if len(self.queue) == self.wsize:
            self.cursum -= self.queue.popleft()
        self.queue.append(val)
        return self.cursum / len(self.queue)
```

```python
class MovingAverage(object):

    def __init__(self, size):
        self.queue = deque(maxlen=size)

    def next(self, val):
        self.queue.append(val)
        return sum(queue) / len(queue)
```


don't be dumb:
```python
from collections import deque

q = deque()
size = 3
items = [1,2,3,4,5]

for i in items:
    runsum = q[-1] + i if q else i
    if len(q) + 1 > size:
        minus = q.popleft()
        print('popleft', runsum, minus)
        runsum -= minus # this is wrong because we decremented the old running sum
    q.append(runsum)
    print(q,runsum)

print('***')

q = deque()

cumsum = 0
for i in items:
    cumsum += i
    if len(q) == size:
        minus = q.popleft()
        print('popleft', cumsum, minus)
        cumsum -= minus
    q.append(i) # this is correct because we decremented the old value
    print(q, cumsum)
```