- we want to pay attention to gains, and less than 0 isn't worth it, so if you had a -n gain vs. 0, you'd take 0 and try to disregard the -n path
- the local node value = gain on the left + current value + gain on the right #
- we check these local sums against the global max bag
- but from the child, we pass up to the parent only the current value + max of the gain on either the left or the right - this is all the parent cares about to get the final answer #

```python
class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
        self.max = float('-inf')
        
        def max_gain(node):
            if not node: return 0
            left_gain = max(max_gain(node.left), 0)
            right_gain = max(max_gain(node.right), 0)
            local_sum = node.val + left_gain + right_gain #
            self.max = max(self.max, local_sum)
            return node.val + max(left_gain, right_gain) #
        
        max_gain(root)
        
        return self.max
```