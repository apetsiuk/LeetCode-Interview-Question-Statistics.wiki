# 1. [Two Sum](https://leetcode.com/problems/two-sum/)

Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target. You may assume that each input would have exactly one solution, and you may not use the same element twice. You can return the answer in any order.

```
#include <unordered_map>
 
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp;
       
        for(int i = 0; i < nums.size(); i++){
            if(mp.find(target - nums[i]) == mp.end())
                mp[nums[i]] = i;
            else
                return {mp[target - nums[i]], i};
        }
 
        return {-1, -1};
    }
};
```

![image](https://github.com/apetsiuk/LeetCode-Interview-Question-Statistics/assets/35607411/0b9e0805-d7d2-4f5d-8b07-956a4f24f38c)

**Time/Space: O(N)/O(N)**

---

# 238. [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
