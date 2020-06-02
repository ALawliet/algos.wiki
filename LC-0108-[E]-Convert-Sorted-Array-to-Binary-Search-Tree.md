```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def sortedArrayToBST(self, nums: List[int]) -> TreeNode:
        def helper(start, end):
            if start > end: return None # size 0 
            if start == end: return TreeNode(A[start]) # size 1
            mid = (start + end) // 2
            rootnode = TreeNode(A[mid])
            rootnode.left = helper(start, mid - 1)
            rootnode.right = helper(mid + 1, end)
            return rootnode
        
        A = nums
        return helper(0, len(A) - 1)
        
        
```