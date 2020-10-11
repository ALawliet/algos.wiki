![](https://zxi.mytechroad.com/blog/wp-content/uploads/2017/09/295-ep51-2.png)

balance the min heap first

```python
class MedianFinder:
    def __init__(self):
        self.smallMaxHeap = []  # the smaller half of the list, max heap (invert min-heap)
        self.largeMinHeap = []  # the larger half of the list, min heap

    def addNum(self, num):
        if len(self.smallMaxHeap) == len(self.largeMinHeap):
            heappush(self.largeMinHeap, -heappushpop(self.smallMaxHeap, -num))
        else:
            heappush(self.smallMaxHeap, -heappushpop(self.largeMinHeap, num))

    def findMedian(self):
        if len(self.smallMaxHeap) == len(self.largeMinHeap):
            return (self.largeMinHeap[0] - self.smallMaxHeap[0]) / 2.0
        else:
            return float(self.largeMinHeap[0])
        


# Your MedianFinder object will be instantiated and called as such:
# obj = MedianFinder()
# obj.addNum(num)
# param_2 = obj.findMedian()
```