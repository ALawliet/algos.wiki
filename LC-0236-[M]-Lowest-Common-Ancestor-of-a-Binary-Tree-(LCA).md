```python
class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        def dfs(node):
            if not node.left or not node.right:
                pass

            # bottom-up
            # if we get an L or R node back, it means it found p or q, else we hit the leaf and didn't find one
            L_with_p_or_q = R_with_p_or_q = None
            if node.left:
                L_with_p_or_q = dfs(node.left)
            if node.right:
                R_with_p_or_q = dfs(node.right)

            # if looking for me, return myself
            if node in (p, q):
                return node  
            # if both children returned a node, means both p and q found so parent is LCA
            elif L_with_p_or_q and R_with_p_or_q:
                return node
            # either one of the chidren returned a node, meaning either p or q found on left or right branch
            # Ex: assuming 'p' found in left child and right child returned 'None'. This means 'q' is
            # somewhere below node where 'p' was found so we don't need to search all the way, 
            # because in such scenarios, node where 'p' found is LCA
            else:
                return L_with_p_or_q or R_with_p_or_q
            
        return dfs(root)
```