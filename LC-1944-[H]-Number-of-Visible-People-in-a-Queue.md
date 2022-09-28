```python
class Solution:
    def canSeePersonsCount(self, heights: List[int]) -> List[int]:
        n = len(heights)
        count = [0] * n
        visible_right = []
        
        for r in range(n-1, -1, -1):
            # if r is taller than the person(s) on their right, they block that person(s) for all the remaining on the left
            while visible_right and heights[r] > visible_right[-1]:
                visible_right.pop() # remove the shorter person(s) for the remaining on the left cause they are blocked
                count[r] += 1 # i can see the shorter person(s)
                
            # they can always see the immediate person on the right whether taller/shorter as long as there is one
            if visible_right:
                count[r] += 1
                
            visible_right.append(heights[r])
            
        return count
```