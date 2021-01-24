hashmap with collections of circular diffs as keys
```
Your input
["abc","bcd","acef","xyz","az","ba","a","z"]
stdout
(24, 1, 1)
(24, 1, 1)
(21, 2, 2, 1)
(24, 1, 1)
(1, 25)
(1, 25)
(0,)
(0,)
```

% 26 to normalize the wraparound case
```
a + 1 = b
z + 1 = a

>>> (ord('b') - ord('a')) % 26
1
>>> (ord('a') - ord('z')) % 26
1
```

---

```python
class Solution:
    def groupStrings(self, strings: List[str]) -> List[List[str]]:
        hashmap = {}
        for s in strings:
            key = ''
            for i in range(len(s)):
                circular_diff = (ord(s[i]) - ord(s[i-1])) % 26
                key += str(circular_diff)
            hashmap[key] = hashmap.get(key, []) + [s]
        return list(hashmap.values())
```