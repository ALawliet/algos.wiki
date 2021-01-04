instantiate the SparseVectors with maps of index => non-zero number and only compute those indexes

---

```python
class SparseVector:
    def __init__(self, nums: List[int]):
        self.nonzeros = {}
        for i, x in enumerate(nums):
            if x != 0:
                self.nonzeros[i] = x

    def dotProduct(self, other: 'SparseVector') -> int:
        res = 0
        # iterate through each non-zero element in this sparse vector
        # update the dot product if the corresponding index has a non-zero value in the other vector
        for i, x in self.nonzeros.items():
            if i in other.nonzeros:
                res += x * other.nonzeros[i]
        return res
```

```python
class SparseVector:
	def __init__(self, A: List[int]):
		self.m = {i: x for i, x in enumerate(A) if x}
	def dotProduct(self, other: 'SparseVector') -> int:
		return sum([x * y for i, x in self.m.items() for j, y in other.m.items() if i == j])
```