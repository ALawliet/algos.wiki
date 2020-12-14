DFS

```python
class Solution:
    def __init__(self):
        self.res = 0
    
    def helper(self, item, depth):
        if item.isInteger():
            self.res += item.getInteger() * depth
        else:
            for x in item.getList():
                self.helper(x, depth+1)
    
    def depthSum(self, nestedList: List[NestedInteger]) -> int:
        for item in nestedList:
            self.helper(item, 1)
        return self.res 
```