```python
class MovingAverage(object):

    def __init__(self, size):
        self.q = deque()
        self.len_window = size
        self.cumsum = 0

    def next(self, val):
        self.cumsum += val
        if len(self.q) == self.len_window:
            self.cumsum -= self.q.popleft()
        self.q.append(val)
        return self.cumsum / len(self.q)
```

```python
class MovingAverage(object):

    def __init__(self, size):
        self.q = deque(maxlen=size)

    def next(self, val):
        self.q.append(val)
        return sum(q) / len(self.q)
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