You are given a binary string s of length n, where:

'1' represents an active section.
'0' represents an inactive section.
You can perform at most one trade to maximize the number of active sections in s. In a trade, you:

Convert a contiguous block of '1's that is surrounded by '0's to all '0's.
Afterward, convert a contiguous block of '0's that is surrounded by '1's to all '1's.
Additionally, you are given a 2D array queries, where queries[i] = [li, ri] represents a substring s[li...ri].

For each query, determine the maximum possible number of active sections in s after making the optimal trade on the substring s[li...ri].

Return an array answer, where answer[i] is the result for queries[i].

Note

For each query, treat s[li...ri] as if it is augmented with a '1' at both ends, forming t = '1' + s[li...ri] + '1'. The augmented '1's do not contribute to the final count.
The queries are independent of each other.
 

Example 1:

Input: s = "01", queries = [[0,1]]

Output: [1]

Explanation:

Because there is no block of '1's surrounded by '0's, no valid trade is possible. The maximum number of active sections is 1.

Example 2:

Input: s = "0100", queries = [[0,3],[0,2],[1,3],[2,3]]

Output: [4,3,1,1]

Explanation:

Query [0, 3] → Substring "0100" → Augmented to "101001"
Choose "0100", convert "0100" → "0000" → "1111".
The final string without augmentation is "1111". The maximum number of active sections is 4.

Query [0, 2] → Substring "010" → Augmented to "10101"
Choose "010", convert "010" → "000" → "111".
The final string without augmentation is "1110". The maximum number of active sections is 3.

Query [1, 3] → Substring "100" → Augmented to "11001"
Because there is no block of '1's surrounded by '0's, no valid trade is possible. The maximum number of active sections is 1.

Query [2, 3] → Substring "00" → Augmented to "1001"
Because there is no block of '1's surrounded by '0's, no valid trade is possible. The maximum number of active sections is 1.

Example 3:

Input: s = "1000100", queries = [[1,5],[0,6],[0,4]]

Output: [6,7,2]

Explanation:

Query [1, 5] → Substring "00010" → Augmented to "1000101"
Choose "00010", convert "00010" → "00000" → "11111".
The final string without augmentation is "1111110". The maximum number of active sections is 6.

Query [0, 6] → Substring "1000100" → Augmented to "110001001"
Choose "000100", convert "000100" → "000000" → "111111".
The final string without augmentation is "1111111". The maximum number of active sections is 7.

Query [0, 4] → Substring "10001" → Augmented to "1100011"
Because there is no block of '1's surrounded by '0's, no valid trade is possible. The maximum number of active sections is 2.

Example 4:

Input: s = "01010", queries = [[0,3],[1,4],[1,3]]

Output: [4,4,2]

Explanation:

Query [0, 3] → Substring "0101" → Augmented to "101011"
Choose "010", convert "010" → "000" → "111".
The final string without augmentation is "11110". The maximum number of active sections is 4.

Query [1, 4] → Substring "1010" → Augmented to "110101"
Choose "010", convert "010" → "000" → "111".
The final string without augmentation is "01111". The maximum number of active sections is 4.

Query [1, 3] → Substring "101" → Augmented to "11011"
Because there is no block of '1's surrounded by '0's, no valid trade is possible. The maximum number of active sections is 2.

 

Constraints:

1 <= n == s.length <= 105
1 <= queries.length <= 105
s[i] is either '0' or '1'.
queries[i] = [li, ri]
0 <= li <= ri < n

```cpp
class Solution {
public:
    vector<int> maxActiveSectionsAfterTrade(string s,
                                            vector<vector<int>>& queries) {
        int n = s.length(), m = queries.size();
        int cnt1 = count(s.begin(), s.end(), '1');
        // left[i]: represents the length of the continuous block ending at
        // position i, which is the same as s[i]
        vector<int> left(n, -1);
        // right[i]: represents the length of the continuous block starting at
        // position i with the same value as s[i]
        vector<int> right(n, -1);

        for (int i = 0; i < n; i++) {
            left[i] = (i > 0 && s[i - 1] == s[i]) ? left[i - 1] + 1 : 1;
        }
        for (int i = n - 1; i >= 0; i--) {
            right[i] = (i < n - 1 && s[i + 1] == s[i]) ? right[i + 1] + 1 : 1;
        }

        vector<int> ans(m, -1);
        int block_size = (int)sqrt(n);
        // query with length greater than block length
        vector<tuple<int, int, int, int>> longQueries;

        auto brute_force = [&](int l, int r) -> int {
            int i = l;
            int best = 0;
            int prev = INT_MIN;

            while (i <= r) {
                int start = i;
                while (i <= r && s[i] == s[start]) {
                    i++;
                }
                if (s[start] == '0') {
                    int cur = i - start;
                    best = (prev != INT_MIN && prev + cur > best) ? prev + cur
                                                                  : best;
                    prev = cur;
                }
            }
            return best;
        };

        for (int i = 0; i < m; i++) {
            int l = queries[i][0], r = queries[i][1];
            if (r - l + 1 > block_size) {
                longQueries.push_back({l / block_size, l, r, i});
            } else {
                // queries shorter than block length, brute-force calculation
                ans[i] = cnt1 + brute_force(l, r);
            }
        }

        // sort by the ID of the block where the left endpoint is located as the
        // first keyword, and by the right endpoint as the second keyword
        sort(longQueries.begin(), longQueries.end(),
             [](const tuple<int, int, int, int>& a,
                const tuple<int, int, int, int>& b) {
                 if (get<0>(a) != get<0>(b)) return get<0>(a) < get<0>(b);
                 return get<2>(a) < get<2>(b);
             });

        deque<int> subZeroBlocks;
        int L = 0, R = 0, bestGain = 0;

        for (int i = 0; i < longQueries.size(); i++) {
            int bid = get<0>(longQueries[i]);
            int l = get<1>(longQueries[i]);
            int r = get<2>(longQueries[i]);
            int qid = get<3>(longQueries[i]);

            if (i == 0 || bid > get<0>(longQueries[i - 1])) {
                // traverse to a new block, perform initialization operations
                L = (bid + 1) * block_size -
                    1;  // L is initialized as the right endpoint of the block
                R = (bid + 1) * block_size;  // R is initialized to the left
                                             // endpoint of the next block
                subZeroBlocks.clear();
                bestGain = 0;
            }

            while (R <= r) {
                int sz = min(r - R + 1, right[R]);
                if (s[R] == '0') {
                    if (!subZeroBlocks.empty() && s[R - 1] == '0') {
                        subZeroBlocks.back() += sz;
                    } else {
                        subZeroBlocks.push_back(sz);
                    }
                    if (subZeroBlocks.size() >= 2) {
                        bestGain =
                            max(subZeroBlocks.back() +
                                    subZeroBlocks[subZeroBlocks.size() - 2],
                                bestGain);
                    }
                }
                R += sz;
            }

            // before moving the left endpoint L, backup the value of bestGain
            int tmp_bestGain = bestGain;
            // value of the first element of subZeroBlocks before moving the
            // left endpoint
            int tmp_firstValue =
                subZeroBlocks.empty() ? -1 : subZeroBlocks.front();
            // the number of digits added from the left during the process of
            // recording the movement of the left endpoint L
            int cnt = 0;

            while (L >= l) {
                int sz = min(L - l + 1, left[L]);
                if (s[L] == '0') {
                    if (!subZeroBlocks.empty() && s[L + 1] == '0') {
                        subZeroBlocks.front() += sz;
                    } else {
                        subZeroBlocks.push_front(sz);
                        cnt++;
                    }
                    if (subZeroBlocks.size() >= 2) {
                        bestGain =
                            max(subZeroBlocks[0] + subZeroBlocks[1], bestGain);
                    }
                }
                L -= sz;
            }

            // answering inquiries
            ans[qid] = bestGain + cnt1;
            // restore left endpoint L
            L = (bid + 1) * block_size - 1;
            // restore bestGain
            bestGain = tmp_bestGain;
            // restore subZeroBlocks
            for (int j = 0; j < cnt; j++) {
                subZeroBlocks.pop_front();
            }
            if (tmp_firstValue != -1) {
                subZeroBlocks[0] = tmp_firstValue;
            }
        }
        return ans;
    }
};
```
