- load order into a hashmap
- loop pairs of words
- loop pairs of chars up to shorter word
check cases:
1. chars are same
2. if not same, chars passed or failed by hashmap
3. if not passed by hashmap, shorter word comes first due to blank

```python
class Solution:
    def isAlienSorted(self, words, order):
        # compare 2 words at a time
        # compare 2 chars of each word at a time
        # use a hashmap fast lookup order
        
        order_to_index = {}
        for i in range(len(order)):
            order_to_index[order[i]] = i

        print(order_to_index)
            
        for w1, w2 in zip(words, words[1:]):
            print(w1, w2)
            
            for c1, c2 in zip(w1, w2):
                print(c1, c2)
                # if the chars are the same, skip this pair of chars and go to the enxt
                if c1 == c2: continue # to next chars
                
                # if they are not, then we are out of order
                if not order_to_index[c1] < order_to_index[c2]: return False
                
                # else we are good, skip the rest of chars and go to next word
                break # to next words
                # if we skipped the chars cuz they passed, then just continue to the next word

            # if we just finished looping (no breaks) thru all the chars of the shorter string, then check the lengths
            else:
                # we exhausted the shorter string from the loop, which should have been in the 1st position because blank < any other char
                if not len(w1) < len(w2): return False

            # to next words
                
        return True
```