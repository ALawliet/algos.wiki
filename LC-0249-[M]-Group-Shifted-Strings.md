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
```python
a + 1 = b
z + 1 = a

>>> ord('b')
98
>>> ord('a')
97
>>> ord('z')
122

>>> (ord('b') - ord('a')) % 26
0 r 1
>>> (ord('a') - ord('z')) % 26
25 r 1
```

---

```python
class Solution:
    def groupStrings(self, strings: List[str]) -> List[List[str]]:
        shifts_to_strs = defaultdict(list)

        for s in strings:
            shifts = ''
            for i in range(len(s)):
                c_head, c_tail = s[i], s[i-1] # if 'abc', then 'ac', 'ba', 'cb'
                circ_diff = (ord(c_head) - ord(c_tail)) % 26
                shifts += str(circ_diff)

                print(c_head, c_tail, circ_diff)
            print(shifts)

            shifts_to_strs[shifts].append(s)

        return shifts_to_strs.values()
```