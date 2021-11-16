- the rightmost building always has an ocean view and we need to keep track of the tallest building so far
- go backwards from right to left to check if any other buildings to the left can see above the last building with an ocean view which has the max height
- since we iterated backwards we should use a deque to append to the front to get the correct order

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        tallest = heights[-1]
        res = deque([len(heights)-1])
        # print(res)
        for i in range(len(heights) - 2, -1, -1):
            # print(i, heights[i])
            if heights[i] <= tallest: # just do heights[i] > tallest... 
                continue
            else:
                res.appendleft(i)
                tallest = heights[i]
        return res
            
```

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        n = len(heights)
        res = deque([n-1])
        maxHeight = heights[n-1]
        r = n - 2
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
        r = n - 2
        while r >= 0:
            if heights[r] > heights[res[0]]: # leftmost
                res.appendleft(r)
            r -= 1
        return res
```

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        res = [n-1]
        for i in range(n-2, -1, -1):
            if heights[i] > heights[res[-1]]: # rightmost
                res.append(i)
        res.reverse()
        return res
```

```python
class Solution:
    def findBuildings(self, heights: List[int]) -> List[int]:
        res = deque([n-1])
        for i in range(n-2, -1, -1):
            if heights[i] > heights[res[0]]: # leftmost
                res.appendleft(i)
        return res
```