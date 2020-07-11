load order into a hashmap
loop pairs of words
loop pairs of chars up to shorter word
check cases:
1. chars are same
2. if not same, chars passed or failed by hashmap
3. if not passed by hashmap, shorter word comes first

```python
class Solution:
    def isAlienSorted(self, words, order):
        # compare 2 words at a time for all the words
        # compare 2 letters at a time for all the words
        # use a hashmap to check order and the constraints
        
        hashmap = {}
        for i in range(len(order)):
            c = order[i]
            hashmap[c] = i

        print(hashmap)
            
        for i in range(len(words)-1):
            w1, w2 = words[i], words[i+1]
            print(w1, w2)
            
            shorter = min(len(w1), len(w2))
            
            j = 0
            passed = False
            while j < shorter:
                c1, c2 = w1[j], w2[j]
                print(c1, c2)
                # if the chars are the same, skip this pair of chars and go to the enxt
                if (c1 == c2): 
                  j += 1
                  continue # to next chars
                
                # if they are not, then we are out of order
                if (hashmap[c1] > hashmap[c2]):
                    return False
                else:
                    # if we are good, skip the charccters and go to next word
                    passed = True
                    break # to next words
                    
            # we skipped the chars cuz they were passed, then just continue to the next wrord
            # if we just finished looping thru all the chars of the shorter string, then check the lengths
            if not passed:
                # we exhausted the shorter string, which should have been in the 1st position because blank < any other char
                if (len(w1) > len(w2)): return False
            else:
                continue # to next words
                
        return True
```