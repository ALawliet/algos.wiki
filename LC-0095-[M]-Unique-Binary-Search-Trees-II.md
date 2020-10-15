![](https://leetcode.com/problems/unique-binary-search-trees-ii/Figures/96_BST.png)

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def generateTrees(self, n: int) -> List[TreeNode]:
        def helper(s, e):
            if s > e: return [None]
            res = []
            for i in range(s, e + 1):
                left_subtree = helper(s, i - 1) # (i - 1) - 0 + 1
                right_subtree = helper(i + 1, e) # (n) - i + 1
                for left in left_trees:
                    for right in right_trees:
                        root = TreeNode(i)
                        root.left = left_subtree 
                        root.right = right_subtree 
                        res.append(root)
            return res
        
        return helper(1, n) if n else []
        
```