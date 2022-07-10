Excellent work! I made more notes to understand the solution:

With Divide and Conquer, you first suppose you sovled two halves of array fisrt[i] = sum (0..i) and counted the possible qualified ranges (sum of subarray of [lower, upper]) in each half. Then if you find all the qualified range crossing left half and right half then you complete the answer.

Note you’ve already sorted first[i] in left half and right half. You pick a left element of first array in left half, call it “left”. And you then pick a right in right half. For each left: Right – left is a range sum across left half and right half. Check it meet [lower, upper] or not. If the range sum is too small? Simply increase right. Too large? Stop, you don’t need to increase right pointer anymore, because first is sorted and increasing right can only make the sum larger.

Therefore for each left, you

find min right index (i) that meets right – left >= lower,

find max right index (j) that meets right – left > upper,

the j – i is the number of valid range sums. Then you iterate next left and search the according answer.

A side note is when left increase one element, the right-left can only become smaller, what you only need to do is increase right to find larger range sum so that it is valid. Therefore the two loops only takes linear time.

```python
class Solution:
    def countRangeSum(self, nums: List[int], lower: int, upper: int) -> int:
        def count(nums):
            if not nums:
                return 0
            
            if len(nums) == 1:
                return lower <= nums[0] <= upper
            
            m = len(nums) // 2
            left = nums[:m]
            right = nums[m:]
            ans = count(left) + count(right)

            # This part is searching for all compounds of the left with the right part.
            # Start from the middle, accumulate left array from right to left, and right array from left to right.
            # Sample: [5, -2, -1, 3] --> acc_left: [3, -2], acc_right: [-1, 2]
            #
            # With each prefix sum in the right part, we search for all possible suffix sums in the left part to have the final sum
            # in [lower, upper]. This can be done by a binary search after sorting the prefix sum of the left part. We don't
            # need to care about the original position of the sum this time.
            acc_left = sorted(accumulate(left[::-1]))
            acc_right = list(accumulate(right))
            for r in acc_right:
                ans += bisect_right(acc_left, upper - r) - bisect_left(acc_left, lower - r)
            return ans

        return int(count(nums))
    
 # prefix-sum + merge-sort | time complexity: O(nlogn)
    def countRangeSum(self, nums: List[int], lower: int, upper: int) -> int:
        prefixsums = [0]
        for x in nums:
            prefixsums.append(prefixsums[-1] + x)
            
		# inclusive
        def mergesort(l,r):
            if l >= r:
                return 0
            m = (l+r) // 2
            count = mergesort(l,m) + mergesort(m+1,r)
			
            i = j = m+1
            # O(n)
            for left in prefixsums[l:m+1]:
                while i <= r and prefixsums[i] - left < lower:
                    i += 1
                while j <= r and prefixsums[j] - left <= upper:
                    j += 1
                count += j-i
                
            prefixsums[l:r+1] = sorted(prefixsums[l:r+1])
            return count
			
        return mergesort(0, len(prefixsums)-1)
    
# prefix-sum + hashmap | time complexity: O(n+(upper-lower+1)*n) => TLE
#     def countRangeSum(self, nums: List[int], lower: int, upper: int) -> int:
#         cumsum = [0]
#         for n in nums:
#             cumsum.append(cumsum[-1]+n)
        
#         import collections
#         record = collections.defaultdict(int)
        
#         res = 0
#         for csum in cumsum:
#             for target in range(lower,upper+1):
#                 if csum - target in record:
#                     res += record[csum - target]
#             record[csum] +=1
#         return res
```