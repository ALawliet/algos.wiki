```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None

from queue import Queue

class Solution:
    def levelOrder(self, root: TreeNode) -> List[List[int]]:
        if not root: return []
        
        levels = []
        
        Q = Queue()
        Q.put(root)
        
        while not Q.empty():
            level_size = Q.qsize()
            level_nodes = []
            
            for i in range(level_size): # iterate across the level
                node = Q.get()

                level_nodes.append(node.val)
                
                if node.left:
                    Q.put(node.left)
                if node.right:
                    Q.put(node.right)
                    
            levels.append(level_nodes)
            
        return levels
```