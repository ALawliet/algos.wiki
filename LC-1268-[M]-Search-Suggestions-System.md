```python
class Solution:
    def suggestedProducts(self, products: List[str], searchWord: str) -> List[List[str]]:
        products.sort()
        cur = ''
        ans = []
        for c in searchWord:
            cur += c
            i = bisect.bisect_left(products, cur)
            ans.append([product for product in products[i:i+3] if product.startswith(cur)])
        return ans
```