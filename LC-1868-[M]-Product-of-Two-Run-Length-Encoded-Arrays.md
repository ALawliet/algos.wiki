```
For example, nums = [1,1,1,2,2,2,2,2] is represented by the run-length encoded array encoded = [[1,3],[2,5]]. Another way to read this is "three 1's followed by five 2's".
```

```python
class Solution:
    def findRLEArray(self, encoded1: List[List[int]], encoded2: List[List[int]]) -> List[List[int]]:
        product_encoded = []

        e1_index = 0
        e2_index = 0

        while e1_index < len(encoded1) and e2_index < len(encoded2):
            # [0] = val, [1] = freq
            e1_val, e1_freq = encoded1[e1_index]
            e2_val, e2_freq = encoded2[e2_index]

            product_val = e1_val * e2_val
            product_freq = min(e1_freq, e2_freq)

            # in-place subtract the freqs
            encoded1[e1_index][1] -= product_freq
            encoded2[e2_index][1] -= product_freq

            # in-place check and move the pointers if no freq mains
            if encoded1[e1_index][1] == 0: e1_index += 1
            if encoded2[e2_index][1] == 0: e2_index += 1

            # we can check the last product cause it's in order
            if not product_encoded or product_encoded[-1][0] != product_val:
                # new value and add it to the list
                product_encoded.append([product_val, product_freq])
            else:
                # old value and just count it
                product_encoded[-1][1] += product_freq

        return product_encoded
```