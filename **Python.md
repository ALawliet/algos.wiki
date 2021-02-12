```python
for w1, w2 in zip(words, words[1:]):
    for c1, c2 in zip(w1, w2):
```

```python
# rightmost = bisect = bisect_right
bisect.bisect = bisect.bisect_right
bisect.bisect_left(l, (e.end,))
```

```python
floor() # take floor
int() # truncate 
```

```python
heappush(self.smallMaxHeap, -num) # add to max heap
-heappop(self.smallMaxHeap) # pop from max heap
```

```python
prefix_sums = [sum(input[:i+1]) for i in range(len(input))]

prefix_sums = list(itertools.accumulate(input))
```

```python
>>> ord('5')
53
>>> ord('0')
48
>>> ord('5') - ord('0')
5
```

```python
carry, r = divmod(n1 + n2 + carry, 10)
quotient, r = divmod(5, 2) # => 2, 1
```

```python
Q = iter(data) = deque(data)
node = next(Q) = Q.popleft()
```