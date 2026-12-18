You are given an integer array nums.

A subarray is arithmetic if the difference between consecutive elements in the subarray is constant.

You can replace at most one element in nums with any integer. Then, you select an arithmetic subarray from nums.

Return an integer denoting the maximum length of the arithmetic subarray you can select.

 

Example 1:

Input: nums = [9,7,5,10,1]

Output: 5

Explanation:

Replace nums[3] = 10 with 3. The array becomes [9, 7, 5, 3, 1].
Select the subarray [9, 7, 5, 3, 1], which is arithmetic because consecutive elements have a common difference of -2.
Example 2:

Input: nums = [1,2,6,7]

Output: 3

Explanation:

Replace nums[0] = 1 with -2. The array becomes [-2, 2, 6, 7].
Select the subarray [-2, 2, 6, 7], which is arithmetic because consecutive elements have a common difference of 4.
 

Constraints:

4 <= nums.length <= 105
1 <= nums[i] <= 105

```cpp
class Solution {
public:
    int longestArithmetic(vector<int>& nums) {
        int n = nums.size(), ans = 0, clean = 0, before = 0, fresh = 0, old = 0;
        double pp = NAN, p = NAN;  // two previous difs
        for (int i = 1; i < n; i++) {
            double d = nums[i] - nums[i - 1];
            old = max(
                d == p ? old + 1 : 0,  // replacement stays where it was
                2 * d == pp + p ? fresh + 1 : 0  // pp and p were averaged, d continues them
            );
            fresh = 2 + (2 * pp == p + d ? before : 0);  // p and d are averaged now
            before = exchange(clean, d == p ? clean + 1 : 1);
            ans = max({ans, clean + 1, fresh, old});  // clean + 1: a free difference next to a plain run
            pp = exchange(p, d);
        }

        return min(ans, n - 1) + 1;
    }
};
```
