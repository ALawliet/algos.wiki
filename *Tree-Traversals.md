```python
class Solution:
    def inorderIterative(self, root: TreeNode) -> List[int]:
        res = []
        stack = []
        while stack or root:
            if root:
                stack.append(root)
                root = root.left
            else:
                node = stack.pop()
                res.append(node.val)
                root = node.right
        return res
```
```python
class Solution:
    def postorderIterative(self, root: TreeNode) -> List[int]:
        res = []
        stack = [root]
        while stack:
            node = stack.pop()
            if node:
                res.append(node.val) # pre-order with stack
                stack.append(node.left)
                stack.append(node.right) # so right goes on top
        return res[::-1] # reverse result
```

```python
class Solution:
    def levelOrder(self, root: TreeNode) -> List[List[int]]:
        res = deque()
        if root is None: return res
        Q = deque([root])
        while Q:
            levelSize = len(Q)
            currentLevel = []
            for _ in range(levelSize):
                currentNode = Q.popleft()
                currentLevel.append(currentNode.val)
                if currentNode.left:
                    Q.append(currentNode.left)
                if currentNode.right:
                    Q.append(currentNode.right)
            res.append(currentLevel)
        return res
```