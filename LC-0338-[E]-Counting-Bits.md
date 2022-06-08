![](https://assets.leetcode.com/users/images/79bc31c6-4e1f-484b-bf9c-0315f26578de_1646108761.7951324.jpeg)

```python
class Solution:
    def countBits(self, n: int) -> List[int]:
        T = [0] * (n + 1)
        offset = 1
        
        for i in range(1, n + 1):
            if offset * 2 == i:
                offset = i
            T[i] = 1 + T[i - offset]
            
        return T
```

```python
def countBits(self, num: int) -> List[int]:
    counter = [0]
    for i in range(1, num+1):
        counter.append(counter[i >> 1] + i % 2)
    return counter
```