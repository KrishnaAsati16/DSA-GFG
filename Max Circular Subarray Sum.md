## 01. Max Circular Subarray Sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-circular-subarray-sum-1587115620/1?source=explore)

### Problem Description

**Task:** Given a circular array arr[], find the maximum possible sum of a non-empty contiguous subarray.In a circular array, a subarray can either be a normal contiguous subarray or wrap around from the end of the array to the beginning.Return the maximum subarray sum considering both cases.Examples:Input: arr[] = [8, -8, 9, -9, 10, -11, 12]

#### Examples

##### Example 1

- **Output:**
```text
23
```
- **Explanation:** The circular subarray [3, 4, 5] gives the maximum sum of 12.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-09 23:29:34
- **Status:** Correct
- **Marks:** 8

```java
class Solution {

    public int maxCircularSum(int[] arr) {
        int totalSum = arr[0];

        int currMax = arr[0];
        int maxSum = arr[0];

        int currMin = arr[0];
        int minSum = arr[0];

        for (int i = 1; i < arr.length; i++) {
            totalSum += arr[i];

            currMax = Math.max(arr[i], currMax + arr[i]);
            maxSum = Math.max(maxSum, currMax);

            currMin = Math.min(arr[i], currMin + arr[i]);
            minSum = Math.min(minSum, currMin);
        }

        if (maxSum < 0) {
            return maxSum;
        }

        return Math.max(maxSum, totalSum - minSum);
    }
}
```

*Generated on: 09/12/2026, 23:30:08*