here we are only given p, q (x is missing)

- store the path from p to root
- then check q to root, first that matches the p path is the LCA

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
        self.parent = None
"""

# recursive set method one path at a time: O(n) time, O(n) space
class Solution2:
    def lowestCommonAncestor(self, p, q):
        p_set = set()
        def traverse_up(node):
            if not node or node in p_set:
                return node
            p_set.add(node)
            return traverse_up(node.parent)
        
        traverse_up(p) # build p_set
        # return traverse_up(p) or traverse_up(q), traverse_up(p) and traverse_up(q) 
        return traverse_up(q) # will return lowest node that was also found in p
    
# trick: find the intersection of a linked list both paths at the same time: O(n) time (but faster), O(1) space
# move to next while you can, then switch to the other pointer
class Solution:
    def lowestCommonAncestor(self, p, q):
        pp, pq = p, q
        while pp != pq:
            pp = pp.parent if pp.parent else q
            pq = pq.parent if pq.parent else p
            
        return pq # or pp
```