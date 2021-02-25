![](https://www.cs.cmu.edu/~fp/courses/15122-f10/recitations/images/bst-ranges.png)

This is definitely not O(n) solution. Please mark the complexity in the title, in order to make people not confused. For every node, you did isValid() and count() for it. This means for every node, you traverse all the nodes belong to this node, which is O(n). That is to say, you did O(n) for each node. So, when you finished the calculation, you did O(n) * n = O(n^2).

```python
class Solution:
    def largestBSTSubtree(self, root: TreeNode) -> int:    
        if not root: return 0
        
        if self.isBST(root, -inf, inf):
            return self.count(root)
        
        return max(self.largestBSTSubtree(root.left), self.largestBSTSubtree(root.right))
    
    def isBST(self, node, _min, _max):
        if not node: return True

        if not _min < node.val < _max: return False

        return self.isBST(node.left, _min, node.val) and self.isBST(node.right, node.val, _max)
    
    def count(self, node):
        if not node: return 0

        return 1 + self.count(node.left) + self.count(node.right)
```

```python
class Solution:
    def largestBSTSubtree(self, root: TreeNode) -> int:
        def dfs(node):
            if not node:
                return 0, inf, -inf
            
            l, l_min, l_max = dfs(node.left)
            r, r_min, r_max = dfs(node.right)
            
            if l_max < node.val < r_min:
                return l + r + 1, min(l_min, node.val), max(r_max, node.val)
            else:
                return max(l, r), -inf, inf
        
        return dfs(root)[0]
```

```python
class Solution(object):
    def largestBSTSubtree(self, root):
        """
        :type root: TreeNode
        :rtype: int
        """
        self.maxsize=0
        def dfs(node):
            if not node: return 0,float('inf'),float('-inf') # count,mmin,mmax
            lcount,lmin,lmax=dfs(node.left)
            rcount,rmin,rmax=dfs(node.right)
            
            if lcount>=0 and rcount>=0 and node.val>lmax and node.val<rmin:
                count=1+lcount+rcount
                self.maxsize=max(self.maxsize,count)
                #mmin=lmin if lmin<float('inf') else node.val
                #mmax=rmax if rmax>float('-inf') else node.val
                mmin=lmin if lcount else node.val
                mmax=rmax if rcount else node.val
                return count, mmin,mmax
            else:
                return -1,float('-inf'),float('inf')
                
        dfs(root)
        return self.maxsize
```

```python
class Solution(object):
    def largestBSTSubtree(self, root):
        """
        :type root: TreeNode
        :rtype: int
        """
        self.rst = 0
        self.dfs(root)
        return self.rst
        
    def dfs(self, root):
        
        if not root:
            return 0, float("inf"), float("-inf")
        
        left = self.dfs(root.left)
        right = self.dfs(root.right)
        
        if left[2] < root.val < right[1]:
            n = left[0] + right[0] + 1
        else:
            n = float("-inf")
            
        self.rst = max(self.rst, n)
        return n, min(root.val, left[1]), max(root.val, right[2])
```