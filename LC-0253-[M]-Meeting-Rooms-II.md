```python
class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
        new_rooms = 0
        first_avail_room = 0
        start = sorted(i[0] for i in intervals)
        end = sorted(i[1] for i in intervals)
        
        for s in range(len(start)):
            if start[s] < end[first_avail_room]: 
                new_rooms += 1
            else: 
                first_avail_room += 1

        return new_rooms
```