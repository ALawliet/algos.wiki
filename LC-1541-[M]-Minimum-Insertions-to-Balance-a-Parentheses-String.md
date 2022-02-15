```python
class Solution:
    def minInsertions(self, s):
            res = 0 # num already added
            right = 0 # num right needed for this pair
            
            for c in s:
                if c == '(':
                    if right % 2: # is odd )
                        res += 1 # by adding 1 () -> ())
                        right -= 1 # we no longer need a right for this pair
                        
                    right += 2 # now we need new pair )) again
                    
                elif c == ')':
                    right -= 1 # we closed this right ) -> .
                    
                    if right < 0: # if we from 0 to -1
                        res += 1 # we need to add ( before it for this pair
                        right += 2 # now we need new pair )) again
                        
            return res + right
```