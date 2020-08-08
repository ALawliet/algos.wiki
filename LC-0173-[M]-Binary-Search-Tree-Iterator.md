inorder traversal with a stack

```python
class BSTIterator:

    def __init__(self, root: TreeNode):
        self.stack = []

        self.push_all_left(root)


    def push_all_left(self, root):
        while root:
            self.stack.append(root)
            root = root.left
        

    def next(self) -> int:
        """
        @return the next smallest number
        """
        node = self.stack.pop()
        self.push_all_left(node.right)
        return node.val
        

    def hasNext(self) -> bool:
        """
        @return whether we have a next smallest number
        """
        return len(self.stack) > 0
```