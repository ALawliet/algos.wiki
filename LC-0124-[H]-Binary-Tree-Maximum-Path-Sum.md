- we want to pay attention to gains, and less than 0 isn't worth it, so if you had a -n gain vs. 0, you'd take 0 and try to disregard the -n path
- the local node value = gain on the left + current value + gain on the right #
- we check these local sums against the global max bag
- but from the child, we pass up to the parent only the current value + max of the gain on either the left or the right - this is all the parent cares about to get the final answer #

This problem isn't particularly well defined. In this case, from each node there are 3 possible path - the root itself, a path via left tree, a path via right tree, and the max sum is the max from these 4 cases (root, root+left, root+right, root+left+right), as you can ignore the negative paths. It doesn't mean all possible path.

```python
class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
        def max_gain(node):
            if not node: return 0
            
            left_gain = max(max_gain(node.left), 0)
            right_gain = max(max_gain(node.right), 0)
            
            # sum AT current node
            local_sum = node.val + left_gain + right_gain #
            
            self.global_sum = max(self.global_sum, local_sum)
            
            # sum FROM current node to next
            return node.val + max(left_gain, right_gain) #
        
        self.global_sum = -math.inf
        max_gain(root)
        return self.global_sum
```

similar to finding Diameter
```python
class MaximumPathSum:

  def find_maximum_path_sum(self, root):
    self.globalMax = -math.inf
    self.find_maximum_path_sum_recursive(root)
    return self.globalMax

  def find_maximum_path_sum_recursive(self, node):
    if node is None:
      return 0

    L = self.find_maximum_path_sum_recursive(node.left)
    R = self.find_maximum_path_sum_recursive(node.right)

    # ignore paths with negative sums, since we need to find the maximum sum we should
    # ignore any path which has an overall negative sum.
    L = max(L, 0)
    R = max(R, 0)

    # maximum path sum AT the current node will be equal to the sum from the left subtree +
    # the sum from right subtree + val of current node
    localMax = L + R + node.val

    # update the global maximum sum
    self.globalMax = max(self.globalMax, localMax)

    # maximum sum of any path FROM the current node will be equal to the maximum of
    # the sums from left or right subtrees plus the value of the current node
    return max(L, R) + node.val
```