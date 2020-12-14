```python
class SparseVector:
    def __init__(self, nums: List[int]):
        self.seen = {}
        for i, n in enumerate(nums):
            if n != 0:
                self.seen[i] = n
        

    # Return the dotProduct of two sparse vectors
    def dotProduct(self, other: 'SparseVector') -> int:
        res = 0
        for i, n in other.seen.items():
            if i in self.seen:
                res += n * self.seen[i]
        return res
        

# Your SparseVector object will be instantiated and called as such:
# v1 = SparseVector(nums1)
# v2 = SparseVector(nums2)
# ans = v1.dotProduct(v2)
```

```python
class SparseVector:
	def __init__(self, A: List[int]):
		self.m = {i: x for i, x in enumerate(A) if x}
	def dotProduct(self, other: 'SparseVector') -> int:
		return sum([x * y for i, x in self.m.items() for j, y in other.m.items() if i == j])
```