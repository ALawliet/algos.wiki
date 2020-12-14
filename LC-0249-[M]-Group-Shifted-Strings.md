```python
class Solution:
    def groupStrings(self, strings: List[str]) -> List[List[str]]:
        hashmap = {}
        for s in strings:
            key = ()
            for i in range(len(s)):
                circular_diff = (ord(s[i]) - ord(s[i-1])) % 26
                key += (circular_diff,)
            hashmap[key] = hashmap.get(key, []) + [s]
        return list(hashmap.values())
```