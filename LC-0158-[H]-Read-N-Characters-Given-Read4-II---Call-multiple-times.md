```python
# The read4 API is already defined for you.
# def read4(buf4: List[str]) -> int:

class Solution(object):
    def __init__(self):
        self.Q = deque()
        
    def read(self, buf, n):
        i = 0
        while i < n:
            if not self.Q:
                # read into queue
                buf4 = [''] * 4
                readn = read4(buf4)
                if readn == 0: break
                self.Q += buf4[:readn]
            else:
                # transfer queue to buffer
                buf[i] = self.Q.popleft()
                i += 1
        return i
```