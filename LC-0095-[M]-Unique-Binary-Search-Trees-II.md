![](https://leetcode.com/problems/unique-binary-search-trees-ii/Figures/96_BST.png)

this is just postorder + double nested for loop template you memorize to generate combinations of trees

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def generateTrees(self, n: int) -> List[TreeNode]:
        def helper(start, end):
            if start > end:
                return [None]

            res = []

            for i in range(start, end + 1):
                left_subtrees = helper(start, i - 1) # (i - 1) - 0 + 1
                right_subtrees = helper(i + 1, end) # (n) - i + 1

                for left_subtree in left_subtrees:
                    for right_subtree in right_subtrees:
                        root = TreeNode(i)
                        root.left = left_subtree 
                        root.right = right_subtree 
                        res.append(root)

            return res
        
        return helper(1, n) if n else []
```