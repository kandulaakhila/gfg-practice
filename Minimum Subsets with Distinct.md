## 01. Minimum Subsets with Distinct

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)

### Problem Description

**Task:** Given an integer array arr[], divide its elements into minimum number of subsets such that no subset contains duplicate elements.Examples:Input: arr[] = [1, 2, 3, 4]Output: 1Explanation: All elements are distinct, so the entire array can be placed in a single subset: [1, 2, 3, 4].Input: arr[] = [1, 2, 3, 3]Output: 2Explanation: Since the element 3 appears twice, at least two subsets are required. We can partition the array into two subsets [1, 2, 3] and [3] or [1, 3] and [2, 3] such that both subsets have distinct elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 23:46:54
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int minSubsets(int[] arr) {
        // code here
        Arrays.sort(arr);

              // Find the max frequency using linear traversal
              int maxCount = 1, res = arr[0], currCount = 1;
              for (int i = 1; i < arr.length; i++) {
                  if (arr[i] == arr[i - 1])
                      currCount++;
                  else
                      currCount = 1;

                  if (currCount > maxCount) {
                      maxCount = currCount;
                      res = arr[i - 1];
                  }
              }

              return maxCount;
          }

}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-29 23:46:33
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int minSubsets(int[] arr) {
        // code here
        Arrays.sort(arr);

              // Find the max frequency using linear traversal
              int maxCount = 1, res = arr[0], currCount = 1;
              for (int i = 1; i < arr.length; i++) {
                  if (arr[i] == arr[i - 1])
                      currCount++;
                  else
                      currCount = 1;

                  if (currCount > maxCount) {
                      maxCount = currCount;
                      res = arr[i - 1];
                  }
              }

              return maxCount;
          }

}
```

*Generated on: 12/29/2026, 11:47:46 PM*