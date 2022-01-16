```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def pathSum(self, root, targetSum):
        self.res = 0
        
        self.cache = {}
        
        def dfs(root, curSum):
            if not root: return None
            
            curSum += root.val

            if curSum == targetSum:
                self.res += 1

            addend = curSum - targetSum # store the diff to the old path sum count, similar idea to 2Sum
            if addend in self.cache:
                self.res += self.cache[addend]

            if curSum in self.cache:
                self.cache[curSum] +=1
            else:
                self.cache[curSum] = 1

            dfs(root.left, curSum)
            dfs(root.right, curSum)

            self.cache[curSum] -=1 # when move to diff branch the cur path sum is longer available
        
        dfs(root, 0)
        
        return self.res
```