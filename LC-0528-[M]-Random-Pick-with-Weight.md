- the probability of picking index i is `w[i] / sum(w)`
- calculate the prefix sums and cum sum
- randomly select a target by multiplying the cum sum with the input length
- find the first prefix sum larger than target (binary search leftmost is faster than linear search)

---

```python
prefix_sums = list(itertools.accumulate(input))
```

```python
class Solution:

    def __init__(self, w: List[int]):
        self.prefix_sums = [sum(w[:i+1]) for i in range(len(w))]
            
    def pickIndex(self):
        x = self.prefix_sums[-1] * random.random()
        l = bisect.bisect_left(self.prefix_sums, x)
        return l
```

```python
class Solution:

    def __init__(self, w: List[int]):
        # self.prefix_sums = []
        # prefix_sum = 0
        # for weight in w:
        #     prefix_sum += weight
        #     self.prefix_sums.append(prefix_sum)
        # self.total_sum = prefix_sum
        
        self.prefix_sums = [sum(w[:i+1]) for i in range(len(w))]
        self.total_sum = self.prefix_sums[-1]

#     def pickIndex(self) -> int:
#         target = self.total_sum * random.random()
#         for i, prefix_sum in enumerate(self.prefix_sums):
#             if target < prefix_sum:
#                 return i
            
    def pickIndex(self):
        target = self.total_sum * random.random()
        n = len(self.prefix_sums)
        l, r = 0, n
        while l < r:
            m = (l + r) // 2
            if target > self.prefix_sums[m]:
                l = m + 1
            else:
                r = m
        return l
        


# Your Solution object will be instantiated and called as such:
# obj = Solution(w)
# param_1 = obj.pickIndex()
```