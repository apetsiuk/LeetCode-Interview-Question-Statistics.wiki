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



*153: [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
31:   [Next Permutation](https://leetcode.com/problems/next-permutation/)
34:   [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)
41:   [First Missing Positive](https://leetcode.com/problems/first-missing-positive/)
42:   [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)
84:   [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)
88:   [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)
283:  [Move Zeroes](https://leetcode.com/problems/move-zeroes/)
349:  [Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/)
380:  [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/)
399:  [Evaluate Division](https://leetcode.com/problems/evaluate-division/)
452:  [Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)
529:  [Minesweeper](https://leetcode.com/problems/minesweeper/)
560:  [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)
973:  [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)
977:  [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)
994:  [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
1010: [Pairs of Songs With Total Durations Divisible by 60](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/)
1095: [Find in Mountain Array](https://leetcode.com/problems/find-in-mountain-array/)
1169: [Invalid Transactions](https://leetcode.com/problems/invalid-transactions/)
1235: [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/)
1293: [Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/)
