```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def pathSum(self, root: TreeNode, sum: int) -> List[List[int]]:
        def dfs(node, slate, slatesum):
            if not node.left and not node.right:
                if slatesum + node.val == sum:
                    self.global_ans.append(slate + [node.val])
                
            if node.left:
                dfs(node.left, slate + [node.val], slatesum + node.val)
            if node.right:
                dfs(node.right, slate + [node.val], slatesum + node.val)
            
        if root is None: return []
        self.global_ans = []
        dfs(root, [], 0)
        return self.global_ans
```
```python
class Solution:
    def pathSum(self, root: TreeNode, s: int) -> List[List[int]]:
        def dfs(node, slate):
            if not node.left and not node.right:
                if sum(s) + node.val == s:
                    self.global_ans.append(slate + [node.val])
                
            if node.left:
                dfs(node.left, slate + [node.val])
            if node.right:
                dfs(node.right, slate + [node.val])
            
        if root is None: return []
        self.global_ans = []
        dfs(root, [])
        return self.global_ans
```