```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def str2tree(self, s: str) -> TreeNode:
        dum = TreeNode(0) # so don't have to check empty stack case
        stack = [dum]
        num = ''
        
        for i in range(len(s)):
            c = s[i]

            if c.isdigit() or c == '-':
                num += c
                
                # 2nd to last or next is not digit
                if i+1 == len(s) or not s[i+1].isdigit():
                    node = TreeNode(int(num))
                    
                    if not stack[-1].left:
                        stack[-1].left = node
                    else:
                        stack[-1].right = node
                        
                    stack.append(node)
                    num = ''
                    
            elif c == '(':
                pass
            
            elif c == ')':
                stack.pop()

        return stack[0].left
```