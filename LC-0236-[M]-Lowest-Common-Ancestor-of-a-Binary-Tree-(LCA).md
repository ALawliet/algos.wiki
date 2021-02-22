```python
class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        def dfs(node):
            # if not node.left or not node.right: pass # leaf don't matter

            # bottom-up
            # if we get an L or R node back, it means that traversal found p or q, else we hit that leaf without finding one
            L_had_p_or_q = R_had_p_or_q = None
            if node.left:
                L_had_p_or_q = dfs(node.left)
            if node.right:
                R_had_p_or_q = dfs(node.right)

            # if looking for me, return myself - node can be LCA of itself
            if node == p or node == q:
                return node  

            # if BOTH children returned a node, means both p and q have been found from both sides, so this current parent node is LCA
            if L_had_p_or_q and R_had_p_or_q:
                return node

            # if EITHER one of the children returned a node, meaning either p or q found on left or right branch
            # Ex: assuming 'p' found in left child and right child returned 'None'. This means 'q' is
            # somewhere below node where 'p' was found so we don't need to search all the way, 
            # because in such scenarios, node where 'p' found is LCA
            return L_had_p_or_q or R_had_p_or_q
            
        return dfs(root)
```