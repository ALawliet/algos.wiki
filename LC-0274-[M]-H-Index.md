bucket/counting sort

```
Wikipedia: "Formally, if f is the function that corresponds to the number of citations for each publication, we compute the h-index as follows: First we order the values of f from the largest to the lowest value. Then, we look for the last position in which f is greater than or equal to the position (we call h this position)."
```

```python
class Solution:
    def hIndex(self, citations: List[int]) -> int:
        citations = sorted(citations, reverse=True)
        h = 0
        for pos, f in enumerate(citations):
            if f > pos:
                h += 1
        return h
```

```python
class Solution(object):
    def hIndex(self, citations):
        n = len(citations)
        buckets = [0 for _ in range(n + 1)]
        
        for num in citations:
            if num >= n:
                buckets[n] += 1
            elif num < n:
                buckets[num] += 1
                
        count = 0
        
        for i in reversed(range(len(buckets))):
            count += buckets[i]
            
            if count >= i:
                return i
                
        return 0
```