doesn't have to be in-order but it's nice because:
```
x > lo
lo <= x <= hi
x < hi
```

if x > lo, you have room to go lower (left)
if x < hi, you have room to go higher (right)

```python
class Solution:
    def rangeSumBST(self, root, low, high):
        def preorder(node):
            if not node: return

            if low <= node.val <= high: self.out += node.val

            if node.val > low:  preorder(node.left)
            if node.val < high: preorder(node.right)
                
        self.out = 0
        preorder(root)
        return self.out
```

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, lo: int, hi: int) -> int:   
        def inorder(root):
            if not root: return
            
            # if root.val > lo:
            inorder(root.left)

            if lo <= root.val <= hi:
                self.sum += root.val 

            # if root.val < hi:
            inorder(root.right)  
        
        self.sum = 0
        inorder(root)
        return self.sum
```

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, lo: int, hi: int) -> int:
        self.sum = 0
        
        def dfs(node):
            if not node.left and not node.right:
                if lo <= node.val <= hi:
                    self.sum += node.val
                return
            
            if node.left:
                dfs(node.left)

            if lo <= node.val <= hi:
                self.sum += node.val
                
            if node.right:
                dfs(node.right)
        
        dfs(root)
        return self.sum
```

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, lo: int, hi: int) -> int:
        if not root: return 0
        
        self.sum = 0

        if root.val > lo:
            self.sum += self.rangeSumBST(root.left, lo, hi)

        if lo <= root.val <= hi:
            self.sum += root.val 

        if root.val < hi:
            self.sum += self.rangeSumBST(root.right, lo, hi)    
            
        return self.sum
```

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, lo: int, hi: int) -> int:        
        def inorder(root):
            if not root: return 0
            
            sum = 0
            
            if root.val > lo:
                sum += inorder(root.left)

            if lo <= root.val <= hi:
                sum += root.val 

            if root.val < hi:
                sum += inorder(root.right)  

            return sum
        
        return inorder(root)
```