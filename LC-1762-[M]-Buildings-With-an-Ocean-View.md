- the rightmost building always has an ocean view
- go from right to left to check if any other buildings to the left can see above the last building with an ocean view which has the max height

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        n = len(heights)
        res = deque([n-1])
        maxHeight = heights[n-1]
        r = n - 1
        while r >= 0:
            if heights[r] > maxHeight:
                res.appendleft(r)
                maxHeight = heights[r]
            r -= 1
        return res
```

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        n = len(heights)
        res = deque([n-1])
        r = n - 1
        while r >= 0:
            if heights[r] > heights[res[0]]:
                res.appendleft(r)
            r -= 1
        return res
```

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        res = [len(heights)-1]
        for i in range(len(heights)-2, -1, -1):
            if heights[i] > heights[res[-1]]:
                res.append(i)
        res.reverse()
        return res
```

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        res = deque([len(heights)-1])
        for i in range(len(heights)-2, -1, -1):
            if heights[i] > heights[res[0]]:
                res.appendleft(i)
        return res
```