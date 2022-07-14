DFS

```python
class Solution:
    def depthSum(self, nestedList: List[NestedInteger]) -> int:
        def dfs(item, depth):
            if item.isInteger():
                self.res += item.getInteger() * depth
            else: # is list
                for x in item.getList():
                    dfs(x, depth+1)
                
        self.res = 0
        for item in nestedList:
            dfs(item, 1)
        return self.res 
```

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