https://leetcode.com/problems/minimum-cost-for-tickets/discuss/810749/Python-by-DP-w-Visualization
https://leetcode.com/problems/minimum-cost-for-tickets/discuss/228421/Python-solution

```python
class Solution:
    def mincostTickets(self, days: List[int], costs: List[int]) -> int:
        # Create dictionary for faster lookup of days
        days_dict = Counter(days)
        
        # Create a table of all the day cost
        # * Instead of creating a 365 days table, we create until the last day on the days list
        T = [0 for i in range(0, days[-1]+1)]
        
        for i in range(0, days[-1]+1):
            # If the current day is not present in the travel days dictionary, it takes the previous value
            if i not in days_dict:
                T[i] = T[i-1]
            else:
                # Used max to identify if the index exists 
                T[i] = min(
                    T[max(0,i-1)] + costs[0], # per days value
                    T[max(0,i-7)] + costs[1], # per week value
                    T[max(0,i-30)] + costs[2] # per year value
                )
       
        return T[-1]
```