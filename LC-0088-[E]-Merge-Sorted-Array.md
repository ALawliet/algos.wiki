- combine the lengths and do it backwards to save space
- if one is done early, copy that shorter one over into the longer one

---

```python
class Solution:
    def merge(self, A: List[int], m: int, B: List[int], n: int) -> None:
        """
        Do not return anything, modify nums1 in-place instead.
        """
        while m and n:
            k = m + n - 1
            if A[m-1] >= B[n-1]:
                A[k] = A[m-1]
                m -= 1
            else:
                A[k] = B[n-1]
                n -= 1
        A[:n] = B[:n]
```