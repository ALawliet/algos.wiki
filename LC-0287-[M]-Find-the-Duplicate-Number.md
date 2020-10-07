cyclic sort - modifies the input
```python
class Solution:
    def findDuplicate(self, nums: List[int]) -> int:
        i = 0
        
        while i < len(nums):
            if nums[i] != i + 1:
                j = nums[i] - 1
                if nums[i] != nums[j]:
                    nums[i], nums[j] = nums[j], nums[i]
                else:
                    return nums[i]
            else:
                i += 1
            
        return -1
```

binary search
```python
class Solution(object):
    def findDuplicate(self, nums):
        lo = 0
        hi = len(nums) - 1
        mid = (hi + lo) / 2
        while hi - lo > 1:
            count = 0
            for k in nums:
                if mid < k <= hi:
                    count += 1
            if count > hi - mid:
                lo = mid
            else:
                hi = mid
            mid = (hi + lo) / 2
        return hi
```

fast/slow pointer
```python
int findDuplicate3(vector<int>& nums)
{
	if (nums.size() > 1)
	{
		int slow = nums[0];
		int fast = nums[nums[0]];
		while (slow != fast)
		{
			slow = nums[slow];
			fast = nums[nums[fast]];
		}

		fast = 0;
		while (fast != slow)
		{
			fast = nums[fast];
			slow = nums[slow];
		}
		return slow;
	}
	return -1;
}
```