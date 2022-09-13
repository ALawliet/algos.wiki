DFS

![](https://assets.leetcode.com/uploads/2021/01/14/nestedlistweightsumex1.png)

![](https://assets.leetcode.com/uploads/2021/01/14/nestedlistweightsumex2.png)

```python
class Solution:
    def depthSum(self, nestedList: List[NestedInteger]) -> int:
        def dfs(item, depth):
            if item.isInteger():
                self.res += item.getInteger() * depth
            else: # is list
                for nestedItem in item.getList():
                    dfs(nestedItem, depth + 1)
                
        self.res = 0
        for item in nestedList:
            dfs(item, 1)
        return self.res 
```