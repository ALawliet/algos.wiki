- a map of the possible ints and a map of the possible words
- try to divide (/) the biggest number we can with recursion
- consider >= 100 because "one hundred"/"one thousand" vs. "eighty"/"ninety"
- then include the remainder (%) with recursion

---

```python
ints = [1000000000, 1000000, 1000, 100, 90, 80, 70, 60, 50, 40, 30, 20, 19, 18, 17, 16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1];
words = ["Billion", "Million", "Thousand", "Hundred", "Ninety", "Eighty", "Seventy", "Sixty", "Fifty", "Forty", "Thirty", "Twenty", "Nineteen", "Eighteen", "Seventeen", "Sixteen", "Fifteen", "Fourteen", "Thirteen", "Twelve", "Eleven", "Ten", "Nine", "Eight", "Seven", "Six", "Five", "Four", "Three", "Two", "One"];

class Solution:
    def numberToWords(self, num: int) -> str:
        if num == 0: return 'Zero'
        return self.helper(num)
    
    def helper(self, num):
        res = ''
        for i in range(len(ints)):
            if num >= ints[i]:
                quotient, remainder = divmod(num, ints[i])
                bigNum = self.helper(quotient) + ' ' if ints[i] >= 100 else ''
                bigWord = words[i]
                rest = self.helper(remainder)
                res = bigNum +  bigWord + ' ' + rest
                break
        return res.strip()
```