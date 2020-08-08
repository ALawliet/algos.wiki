inorder traversal with a stack

```python
class BSTIterator:

    def __init__(self, root: TreeNode):
        self.stack = []

        while root:
            self.stack.append(root)
            root = root.left
        

    def next(self) -> int:
        """
        @return the next smallest number
        """
        node = self.stack.pop()
        x = node.right
        while x:
            self.stack.append(x)
            x = x.left
        return node.val
        

    def hasNext(self) -> bool:
        """
        @return whether we have a next smallest number
        """
        return len(self.stack) > 0
```