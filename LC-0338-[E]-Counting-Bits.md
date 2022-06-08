a bit is just a power of 2

https://www.youtube.com/watch?v=RyBM56RIWrM&ab_channel=NeetCode

![](https://assets.leetcode.com/users/images/d45924a5-11cd-4bba-a19e-e621b2e14109_1646226591.2280958.jpeg)

![](https://assets.leetcode.com/users/images/79bc31c6-4e1f-484b-bf9c-0315f26578de_1646108761.7951324.jpeg)

```python
class Solution:
    def countBits(self, n: int) -> List[int]:
        offset = 1 # this will help to track highest pow(2,n) so far = most significant bit value ex: 1,2,4,8,16...

        T = [0] * (n + 1)
        
        for i in range(1, n + 1):
            if offset * 2 == i: # reach a new power of 2 = most significant bit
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