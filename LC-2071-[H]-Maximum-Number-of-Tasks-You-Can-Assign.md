```python
from sortedcontainers import SortedList

class Solution:
    def maxTaskAssign2(self, tasks: List[int], workers: List[int], pills: int, strength: int) -> int:     
        tasks.sort()
        workers.sort()
        
        def valid(k):
            _workers = workers[-k:] # k strongest workers
            _tasks = SortedList(tasks[:k]) # for k smallest tasks
            remain_pills = pills
            
            for worker in _workers:
                task = _tasks[0]
                if worker >= task:
                    # the worker can finish the min task without pill, just move on
                    _tasks.pop(0)
                elif worker + strength >= task and remain_pills:
                    # the worker cannot finish the min task without pill, but can solve it with pill
                    # remove the max task that the strengthened worker can finish instead
                    remove_task_idx = _tasks.bisect_right(worker + strength)
                    _tasks.pop(remove_task_idx - 1)
                    remain_pills -= 1
                else:
                    return False
            return True
        
        # binary search each answer median => k
        l = 0
        r = min(len(workers), len(tasks))
        while l < r:
            m = (l + r + 1) // 2
            if valid(m):
                l = m
            else:
                r = m - 1
        return l
    
    def maxTaskAssign(self, tasks: List[int], workers: List[int], pills: int, strength: int) -> int:
        def canDo(k):
            _workers = workers[-k:]
            tries = pills

            # biggest task to weakest worker
            for t in tasks[:k][::-1]:
                idx = bisect_left(_workers, t)
                if idx < len(_workers):
                    # we can give it to the weakest worker without the pull
                    _workers.pop(idx)
                elif tries > 0:
                    # we give it to the weakest worker with the pill
                    idx = bisect_left(_workers, t - strength)
                    if idx < len(_workers):
                        _workers.pop(idx)
                        tries -= 1
                else:
                    return False
            return len(_workers) == 0

        tasks = sorted(tasks)
        workers = sorted(workers)
        
        l = 0
        r = min(len(workers), len(tasks)) + 1
        while l + 1 < r:
            m = (l + r) // 2
            if canDo(m):
                l = m
            else:
                r = m
        return l
```