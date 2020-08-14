works for all 3
- for addition/subtraction, just loop and add/subtract
- for multiplication and division, use a stack to get the previous value
- for parens () and grouped expression, use recursion on itself while tracking the end pointer

```python
class Solution:
    def calculate(self, s: str) -> int:
        def push(op, num):
            if op == "+": stack.append(num)
            if op == "-": stack.append(-num)
            if op == "*": stack.append(stack.pop() * num)       # for BC II and BC III
            # truncate NOT floor
            if op == "/": stack.append(int(stack.pop() / num))  # for BC II and BC III
    
        i, num, stack, op = 0, 0, [], "+"
        
        while i < len(s):
            if s[i].isdigit():
                num *= 10 # if we continue on the same num we iterate 10ths places
                num += int(s[i]) # then add the actual number
            elif s[i] in ('+', '-', '*', '/'):
                push(op, num)
                num = 0
                op = s[i]
            elif s[i] == '(':                                   # for BC I and BC III
                num, j = self.calculate(s[i+1:])
                i += j # the recursive call returns and we move past the grouped expression
            elif s[i] == ')':                                   # for BC I and BC III
                push(op, num)
                j = i + 1 # j represents the end of the grouped expression after it is parsed
                return sum(stack), j
            i += 1

        push(op, num)
        return sum(stack)
```