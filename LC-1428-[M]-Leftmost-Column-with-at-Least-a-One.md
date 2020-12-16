binary search leftmost on each row and store the min index
```
T: O(mlogn) = O(n_rows x log(n_cols))
S: O(1)
```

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
        n_rows, n_cols = binaryMatrix.dimensions()
        leftmost_c = n_cols

        def binarysearch_first(A):
            l = 0
            r = n_cols
            while l < r:
                m = (l + r ) // 2
                if binaryMatrix.get(row, m) != 1:
                    l = m + 1
                else:
                    r = m
            return l
        
        for row in range(n_rows):
            l = binarysearch_first(row)  
            leftmost_c = min(leftmost_c, l)
                
        return leftmost_c if leftmost_c != n_cols else -1
```