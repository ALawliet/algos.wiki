DFS

```python
class Solution:
    def depthSum(self, nestedList: List[NestedInteger]) -> int:
        self.sum = 0
        def branch(x, depth):
            for i in x:
                if i.getInteger():
                    self.sum += i.getInteger()*depth
                else:
                    branch(i.getList(),depth+1)
        branch(nestedList,1)
        return self.sum
```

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