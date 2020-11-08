works for all 3
- for addition/subtraction, just loop and add/subtract
- for multiplication and division, use a stack to get the previous value
- for parens () and grouped expression, use recursion on itself while tracking the end pointer

---

int division should truncate towards 0 (`//` breaks with negative numbers)
```
>>> -3/2
-1.5
>>> int(-3/2)
-1
>>> -3//2
-2
>>> math.trunc(-3/2)
-1
```

## II
```python
class Solution:
    def calculate(self, s):
        stack = []
        num, op = 0, '+'
        ops = {
            '+': lambda x: stack.append(x),
            '-': lambda x: stack.append(-x),
            '*': lambda x: stack.append(stack.pop() * x),
            '/': lambda x: stack.append(math.trunc(stack.pop() / x)), # int division should truncate towards 0: int() or math.trunc()
        }
        for i in range(len(s)):
            if s[i].isdigit():
                num = num*10 + int(s[i])
            if s[i] in '+-*/' or i == len(s) - 1:
                ops[op](num) # op is actually the prev op and num is already calculated
                # print(stack) # visualize
                num, op = 0, s[i] # reset
        return sum(stack)
```

## III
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