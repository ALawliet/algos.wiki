prereq: [median data stream](https://github.com/codewithsenpai/algos/wiki/LC-0295-%5BH%5D-Find-Median-from-Data-Stream)
***

```python
class Solution:
    def medianSlidingWindow(self, nums: List[int], k: int) -> List[float]:
        maxHeap = []
        minHeap = []
        result = [0.0 for x in range(len(nums) - k + 1)]
        
        def rebalance():
            if len(maxHeap) - len(minHeap) >= 2:
              heappush(minHeap, -heappop(maxHeap))
            elif len(maxHeap) < len(minHeap):
              heappush(maxHeap, -heappop(minHeap))

        def remove(heap, element):
            ind = heap.index(element)  # find the element
            # move the element to the end and delete it
            heap[ind] = heap[-1]
            del heap[-1]
            # we can use heapify to readjust the elements but that would be O(N),
            # instead, we will adjust only one element which will O(logN)
            if ind < len(heap):
              #heapq.heapify(heap)
              heapq._siftup(heap, ind)
              heapq._siftdown(heap, 0, ind)

        for r in range(len(nums)):
            if not maxHeap or nums[r] <= -maxHeap[0]:
                heappush(maxHeap, -nums[r])
            else:
                heappush(minHeap, nums[r])
                
            rebalance()
            
            if r - k + 1 >= 0:
                if len(maxHeap) == len(minHeap):
                    result[r - k + 1] = (-maxHeap[0] + minHeap[0]) / 2.0
                else:
                    result[r - k + 1] = float(-maxHeap[0])
                    
                elementToBeRemoved = nums[r - k + 1]
                if elementToBeRemoved <= -maxHeap[0]:
                  remove(maxHeap, -elementToBeRemoved)
                else:
                  remove(minHeap, elementToBeRemoved)

                rebalance()
        
        return result
```

```
time: O(n*k)
O(logk) - insert/remove from heap
O(k) - remove from sliding iwndow
space: O(k) store in sliding window
```