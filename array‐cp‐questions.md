## Table of Contents

1. [XOR and Bit Manipulation](#xor-and-bit-manipulation)
   - [Count the Number of Bits to Flip to Convert A to B](#count-the-number-of-bits-to-flip-to-convert-a-to-b)
2. [Kadane's Algorithm](#kadanes-algorithm)
   - [Maximum Subarray Sum (1D)](#maximum-subarray-sum-1d)
   - [Maximum Subarray Sum (2D)](#maximum-subarray-sum-2d)
3. [HashMap Problems](#hashmap-problems)
   - [Longest Subarray with Sum Zero](#longest-subarray-with-sum-zero)
4. [Consecutive Sequences](#consecutive-sequences)
   - [Longest Consecutive Sequence](#longest-consecutive-sequence)
5. [Merging Intervals](#merging-intervals)
   - [Merge Overlapping Intervals](#merge-overlapping-intervals)
6. [Matrix Operations](#matrix-operations)
   - [Spiral Matrix Traversal](#spiral-matrix-traversal)
   - [Matrix Rotation](#matrix-rotation)
7. [Array Rearrangement](#array-rearrangement)
   - [Rearrange Array Alternating Positive and Negative Elements](#rearrange-array-alternating-positive-and-negative-elements)
8. [Profit Calculation](#profit-calculation)
   - [Max Profit by Buying and Selling Stock](#max-profit-by-buying-and-selling-stock)


---

## XOR and Bit Manipulation

### Count the Number of Bits to Flip to Convert A to B

**Question:** Given two integers, find how many bits need to be flipped to convert integer `A` to integer `B`.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

class Solution {
public:
    int countBitsToFlip(int a, int b) {
        int xorValue = a ^ b;
        int count = 0;
        while (xorValue) {
            xorValue &= xorValue - 1;
            count++;
        }
        return count;
    }
};

int main() {
    Solution s;
    cout << s.countBitsToFlip(4, 6);
    return 0;
}
```

**Explanation:**
- The XOR operation between two numbers `A ^ B` identifies which bits are different.
- Brian Kernighan’s Algorithm (`xorValue &= xorValue - 1`) reduces the number of set bits, and the number of iterations is equal to the number of differing bits.
- This method efficiently counts how many bits differ between the two numbers.

---

## Kadane's Algorithm

### Maximum Subarray Sum (1D)

**Question:** Find the maximum sum of a contiguous subarray in a given 1D array.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

class Solution {
public:
    int maxSubArraySum(vector<int>& arr) {
        int maxSum = 0, currentSum = 0;
        for (int num : arr) {
            currentSum += num;
            currentSum = max(currentSum, num);
            maxSum = max(maxSum, currentSum);
        }
        return maxSum;
    }
};

int main() {
    Solution s;
    vector<int> arr = {1, 7, -9, 8, 6};
    cout << s.maxSubArraySum(arr);
    return 0;
}
```

**Explanation:**
- Kadane's Algorithm is used here to find the maximum sum of a contiguous subarray.
- The algorithm iterates through the array, updating `currentSum` by including the current element or starting a new subarray from that element.
- The `maxSum` keeps track of the highest sum encountered.

### Maximum Subarray Sum (2D)

**Question:** Find the maximum sum of a contiguous submatrix in a 2D array.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

class Solution {
public:
    int maxSubArraySum1D(vector<int>& arr) {
        int maxSum = 0, currentSum = 0;
        for (int num : arr) {
            currentSum += num;
            currentSum = max(currentSum, num);
            maxSum = max(maxSum, currentSum);
        }
        return maxSum;
    }

    int maxSubMatrixSum2D(vector<vector<int>>& matrix) {
        int maxSum = 0;
        int rows = matrix.size(), cols = matrix[0].size();
        for (int left = 0; left < cols; ++left) {
            vector<int> temp(rows, 0);
            for (int right = left; right < cols; ++right) {
                for (int i = 0; i < rows; ++i) {
                    temp[i] += matrix[i][right];
                }
                maxSum = max(maxSum, maxSubArraySum1D(temp));
            }
        }
        return maxSum;
    }
};

int main() {
    Solution s;
    vector<vector<int>> matrix = {{1, 2, 3}, {3, -9, 4}, {3, -5, 8}};
    cout << s.maxSubMatrixSum2D(matrix);
    return 0;
}
```

**Explanation:**
- This is an extension of Kadane's Algorithm to 2D arrays.
- We iterate through all possible column pairs and treat each pair as a 1D array, finding the maximum subarray sum using the 1D Kadane’s Algorithm.

---

## HashMap Problems

### Longest Subarray with Sum Zero

**Question:** Find the length of the longest subarray with sum 0 in a given array.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

class Solution {
public:
    int longestSubarrayWithZeroSum(vector<int>& arr) {
        unordered_map<int, int> sumIndexMap;
        int maxLength = 0, sum = 0;
        for (int i = 0; i < arr.size(); i++) {
            sum += arr[i];
            if (sum == 0) {
                maxLength = i + 1;
            }
            if (sumIndexMap.find(sum) != sumIndexMap.end()) {
                maxLength = max(maxLength, i - sumIndexMap[sum]);
            } else {
                sumIndexMap[sum] = i;
            }
        }
        return maxLength;
    }
};

int main() {
    Solution s;
    vector<int> arr = {15, -2, 2, -8, 1, 7, 10, 23};
    cout << s.longestSubarrayWithZeroSum(arr);
    return 0;
}
```

**Explanation:**
- The idea is to use a HashMap to store the sum at each index.
- If the same sum appears again, it means the subarray between the previous occurrence and the current index has a sum of 0.
- The algorithm checks for such subarrays and updates the maximum length accordingly.

---

## Consecutive Sequences

### Longest Consecutive Sequence

**Question:** Find the length of the longest consecutive elements sequence in an unsorted array.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

class Solution {
public:
    int longestConsecutiveSequence(vector<int>& nums) {
        unordered_set<int> numSet(nums.begin(), nums.end());
        int longestStreak = 0;
        for (int num : nums) {
            if (numSet.find(num - 1) == numSet.end()) {
                int currentNum = num;
                int currentStreak = 1;
                while (numSet.find(currentNum + 1) != numSet.end()) {
                    currentNum += 1;
                    currentStreak += 1;
                }
                longestStreak = max(longestStreak, currentStreak);
            }
        }
        return longestStreak;
    }
};

int main() {
    Solution s;
    vector<int> nums = {100, 4, 200, 1, 3, 2};
    cout << s.longestConsecutiveSequence(nums);
    return 0;
}
```

**Explanation:**
- This algorithm uses an unordered set to store the elements of the array.
- For each number, it checks if it is the start of a sequence by verifying if `num - 1` exists.
- It then counts the consecutive sequence starting from that number and updates the maximum length.


## Merging Intervals

### Merge Overlapping Intervals

**Question:** Given a collection of intervals, merge all overlapping intervals.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<vector<int>> mergeIntervals(vector<vector<int>>& intervals) {
        if (intervals.empty()) return {};
        
        // Sort the intervals by their starting times
        sort(intervals.begin(), intervals.end());
        
        vector<vector<int>> merged;
        
        // Start with the first interval
        merged.push_back(intervals[0]);
        
        for (int i = 1; i < intervals.size(); i++) {
            // If the current interval overlaps with the last one in `merged`
            if (intervals[i][0] <= merged.back()[1]) {
                // Merge the current interval with the last interval in `merged`
                merged.back()[1] = max(merged.back()[1], intervals[i][1]);
            } else {
                // If no overlap, add the current interval to `merged`
                merged.push_back(intervals[i]);
            }
        }
        
        return merged;
    }
};

int main() {
    Solution s;
    vector<vector<int>> intervals = {{1, 3}, {2, 6}, {8, 10}, {15, 18}};
    vector<vector<int>> result = s.mergeIntervals(intervals);
    
    for (const auto& interval : result) {
        cout << "[" << interval[0] << ", " << interval[1] << "] ";
    }
    return 0;
}
```

**Explanation:**
- **Problem Statement:** You're given a list of intervals (each interval is a pair of integers where the first integer represents the start time and the second represents the end time). The task is to merge all overlapping intervals into one.
- **Example:** If the intervals are `[[1, 3], [2, 6], [8, 10], [15, 18]]`, after merging, the result would be `[[1, 6], [8, 10], [15, 18]]` because `[1, 3]` overlaps with `[2, 6]` and can be combined into `[1, 6]`.

**Steps:**

1. **Sort the Intervals:** 
   - First, the intervals are sorted based on their start times using the `sort()` function. Sorting is necessary to handle intervals in order and easily merge overlapping ones.

   **Example:** After sorting, intervals look like: `[[1, 3], [2, 6], [8, 10], [15, 18]]`.

2. **Initialize the Result with the First Interval:** 
   - The first interval is added to the `merged` array, which will store the final merged intervals.
   
   **Example:** `merged = [[1, 3]]`

3. **Iterate Through the Remaining Intervals:** 
   - For each subsequent interval, check if it overlaps with the last merged interval by comparing the start of the current interval with the end of the last merged interval.
   
   - **Case 1: Overlapping Intervals:**
     - If the current interval starts before or when the last merged interval ends (`intervals[i][0] <= merged.back()[1]`), merge the two intervals by updating the end of the last merged interval to the maximum of its current end and the end of the current interval.

     **Example:** Interval `[2, 6]` overlaps with `[1, 3]` since `2 <= 3`. So we update `[1, 3]` to `[1, 6]`.
     
     **Updated merged intervals:** `merged = [[1, 6]]`

   - **Case 2: Non-overlapping Intervals:**
     - If the current interval does not overlap with the last merged interval, simply add it to the merged list.
     
     **Example:** Interval `[8, 10]` doesn't overlap with `[1, 6]`, so it is added to `merged`.
     
     **Updated merged intervals:** `merged = [[1, 6], [8, 10]]`
   
4. **Output:** 
   - After processing all the intervals, the `merged` list will contain the merged intervals, which are then returned and printed.

   **Final merged intervals:** `[[1, 6], [8, 10], [15, 18]]`

---

### Summary:
- **Time Complexity:** The time complexity of this solution is `O(n log n)` due to the sorting step, where `n` is the number of intervals. The subsequent merging step runs in linear time `O(n)`, making the overall complexity dominated by the sorting.
- **Space Complexity:** The space complexity is `O(n)` for storing the result.



## Rearranging Array Alternately

**Question:** Given a sorted array, rearrange the array elements alternately such that the maximum element appears first, followed by the minimum, then the second maximum, and so on.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

void rearrangeArray(vector<int>& arr) {
    int n = arr.size();
    int maxIndex = n - 1, minIndex = 0;
    int maxElement = arr[n - 1] + 1;  // Store a number greater than any element in the array
    
    // Modify the array elements such that arr[i] contains both new and old values
    for (int i = 0; i < n; i++) {
        if (i % 2 == 0) {
            // At even index, place the maximum element
            arr[i] += (arr[maxIndex] % maxElement) * maxElement;
            maxIndex--;
        } else {
            // At odd index, place the minimum element
            arr[i] += (arr[minIndex] % maxElement) * maxElement;
            minIndex++;
        }
    }
    
    // Retrieve the new values by dividing each element by maxElement
    for (int i = 0; i < n; i++) {
        arr[i] = arr[i] / maxElement;
    }
}

int main() {
    vector<int> arr = {1, 2, 3, 4, 5, 6};
    rearrangeArray(arr);
    for (int i : arr) {
        cout << i << " ";
    }
    return 0;
}
```

**Explanation:**
- **Problem Statement:** You are given a sorted array, and the goal is to rearrange it alternately by placing the maximum element first, followed by the minimum element, then the second maximum, and so on. For example, `[1, 2, 3, 4, 5, 6]` should become `[6, 1, 5, 2, 4, 3]`.

**Steps:**

1. **Calculate `maxElement`:**
   - We calculate `maxElement` as `arr[n-1] + 1`, which is greater than the largest element in the array.
   
   **Example:** If the array is `{1, 2, 3, 4, 5, 6}`, `maxElement = 6 + 1 = 7`.

2. **Modify the Array in Place:**
   - The key trick here is to store both the new value and the old value at each index in a single variable. This is done using the formula:
     \[
     \text{new element} = \text{current element} + (\text{new value} \% \text{maxElement}) \times \text{maxElement}
     \]
   - At even indices, we place the maximum element by modifying the array element. Similarly, at odd indices, we place the minimum element.

3. **Extract the New Values:**
   - Once all the elements have been modified, we retrieve the new values by dividing each element by `maxElement`.
   
   **Example:** After rearranging, the array would look like this: `[6, 1, 5, 2, 4, 3]`.

---

## Sorting an Array of 0s, 1s, and 2s

**Question:** Given an array containing only 0s, 1s, and 2s, sort the array in-place without using extra space.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

void sort012(vector<int>& arr) {
    int low = 0, mid = 0, high = arr.size() - 1;
    
    while (mid <= high) {
        if (arr[mid] == 0) {
            swap(arr[low], arr[mid]);
            low++;
            mid++;
        } else if (arr[mid] == 1) {
            mid++;
        } else {
            swap(arr[mid], arr[high]);
            high--;
        }
    }
}

int main() {
    vector<int> arr = {0, 1, 2, 0, 1, 2};
    sort012(arr);
    for (int i : arr) {
        cout << i << " ";
    }
    return 0;
}
```

**Explanation:**
- **Problem Statement:** Sort an array containing only the elements 0, 1, and 2. You need to sort the array in-place, without using any extra space.

**Steps:**

1. **Initialize Pointers:**
   - `low` and `mid` both start at 0, and `high` starts at the last index of the array.
   
2. **Three-Way Partitioning (Dutch National Flag Algorithm):**
   - As you iterate over the array, you categorize each element as either 0, 1, or 2 and swap them accordingly:
     - If the element is 0, swap it with the element at the `low` index and increment both `low` and `mid`.
     - If the element is 1, just move to the next element by incrementing `mid`.
     - If the element is 2, swap it with the element at `high` and decrement `high`.

3. **Result:** After the loop, the array will be sorted in place.
   
   **Example:** `{0, 1, 2, 0, 1, 2}` becomes `{0, 0, 1, 1, 2, 2}`.

---

## Longest Consecutive Subsequence

**Question:** Find the length of the longest consecutive elements sequence in an unsorted array.

**Code Explanation:**
```cpp
#include<bits/stdc++.h>
using namespace std;

int longestConsecutive(vector<int>& nums) {
    unordered_set<int> numSet(nums.begin(), nums.end());
    int longestStreak = 0;
    
    for (int num : numSet) {
        if (!numSet.count(num - 1)) {  // Check if `num` is the start of a sequence
            int currentNum = num;
            int currentStreak = 1;
            
            while (numSet.count(currentNum + 1)) {
                currentNum += 1;
                currentStreak += 1;
            }
            
            longestStreak = max(longestStreak, currentStreak);
        }
    }
    
    return longestStreak;
}

int main() {
    vector<int> arr = {100, 4, 200, 1, 3, 2};
    cout << longestConsecutive(arr);
    return 0;
}
```

**Explanation:**
- **Problem Statement:** You are given an unsorted array, and you need to find the length of the longest sequence of consecutive elements.

**Steps:**

1. **Store Elements in a Set:**
   - We store all elements of the array in an `unordered_set` to allow O(1) lookups.

2. **Check for Sequence Starts:**
   - For each element `num`, we check if it is the start of a sequence by verifying that `num - 1` is not in the set.
   - If `num` is the start of a sequence, we incrementally check for consecutive elements (`num + 1`, `num + 2`, etc.) and count the length of the sequence.

3. **Track the Longest Sequence:**
   - We keep track of the longest sequence found during the iterations.
   
   **Example:** For the array `{100, 4, 200, 1, 3, 2}`, the longest consecutive subsequence is `{1, 2, 3, 4}`, and the result is `4`.

---

This covers all the remaining solutions. Each of these problems focuses on different algorithms and data structures like bit manipulation, sorting, set operations, and array manipulations. Let me know if you need any additional explanations!
