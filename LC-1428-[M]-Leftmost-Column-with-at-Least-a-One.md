binary search leftmost on each row and store the min index

---

```python
# """
# This is BinaryMatrix's API interface.
# You should not implement it, or speculate about its implementation
# """
#class BinaryMatrix(object):
#    def get(self, row: int, col: int) -> int:
#    def dimensions(self) -> list[]:

class Solution:
    def leftMostColumnWithOne(self, binaryMatrix: 'BinaryMatrix') -> int:
        rows, cols = binaryMatrix.dimensions()
        smallest_index = cols
        
        n = cols
        def binarysearch_first(A):
            l = 0
            r = n - 1
            while l < r:
                m = (l + r ) // 2
                if binaryMatrix.get(row, m) == 0:
                    l = m + 1
                else:
                    r = m
            return l
        
        for row in range(rows):
            l = binarysearch_first(row)
                    
            if binaryMatrix.get(row, l) == 1:
                smallest_index = min(smallest_index, l)
                
        return -1 if smallest_index == cols else smallest_index
```