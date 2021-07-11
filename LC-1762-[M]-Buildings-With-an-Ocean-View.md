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