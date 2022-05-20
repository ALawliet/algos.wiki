this is some magical pivot combination thing

total number of combinations = number of ascending + descending combinations for each pivot

for every rating = pivot = x we can build
  number of ascending combinations = left side less than x * right side greater than x
  number of descending combinations = left side greater than x * right side less than x

```python
class Solution:
    def numTeams(self, rating: List[int]) -> int:
        asc = dsc = 0
        
        for i, x in enumerate(rating):
            ll = rg = lg = rl = 0
            
            for l in rating[:i]:
                if l < x:
                    ll += 1
                if l > x:
                    lg += 1
                    
            for r in rating[i+1:]:
                if r > x:
                    rg += 1
                if r < x:
                    rl += 1
                    
            asc += ll * rg
            dsc += lg * rl

        return asc + dsc
```