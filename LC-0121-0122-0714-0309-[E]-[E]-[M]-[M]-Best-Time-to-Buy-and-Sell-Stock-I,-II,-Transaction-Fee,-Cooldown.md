= max subarray = Kadane's algorithm, buy low sell high
```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        max_profit = 0
        min_price = float('inf')
        for price in prices:
            min_price = min(min_price, price) # buy lowest
            profit = price - min_price
            max_profit = max(max_profit, profit) # sell highest
        return max_profit
```

greedy post-dictive error, buy if price today was greater than yesterday else don't
```python
# Note: You may not engage in multiple transactions at the same time (i.e., you must sell the stock before you buy again).
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        max_profit = 0
        for i in range(1, len(prices)):
            if prices[i] > prices[i-1]:
                max_profit += prices[i] - prices[i-1]
        return max_profit
```

transaction fee state machine
```python
class Solution:
    def maxProfit(self, prices: List[int], fee: int) -> int:
        cash = 0
        hold = -prices[0]
        for i in range(1, len(prices)):
            cash = max(cash, hold + prices[i] - fee) # sell and complete transaction for a fee
            hold = max(hold, cash - prices[i]) # buy and hold
        return cash
```

cooldown state machine
```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        sold = float('-inf')
        held = float('-inf')
        reset = 0
        
        for price in prices:
            pre_sold = sold
            sold = held + price # sell
            held = max(held, reset - price) # buy
            reset = max(reset, pre_sold) # rest
            
        return max(sold, reset)
```
![](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/Figures/309/309_state_machine.png)