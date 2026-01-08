```md
# Maximum Dot Product of Two Subsequences

##  Problem Statement
Given two integer arrays `nums1` and `nums2`, return the **maximum dot product** between **non-empty subsequences** of the two arrays.

A subsequence is formed by deleting some (or no) elements from an array without changing the order of the remaining elements.

The dot product of two arrays of equal length is defined as the sum of the products of corresponding elements.

---

##  Approach: Dynamic Programming

We use **2D Dynamic Programming** to solve this problem efficiently.

### 🔹 State Definition
Let:

```

dp[i][j]

```

represent the **maximum dot product** obtainable using subsequences from:
- `nums1[0..i]`
- `nums2[0..j]`

with the condition that **at least one pair of elements is selected**.

---

### 🔹 Base Initialization

- `dp[0][0] = nums1[0] * nums2[0]`
- First row:
```

dp[0][j] = max(dp[0][j-1], nums1[0] * nums2[j])

```
- First column:
```

dp[i][0] = max(dp[i-1][0], nums1[i] * nums2[0])

```

These ensure non-empty subsequences.

---

### 🔹 Transition Formula

For each index `(i, j)` where `i > 0` and `j > 0`:

```

dp[i][j] = max(
nums1[i] * nums2[j],                 // start new subsequence
nums1[i] * nums2[j] + dp[i-1][j-1],  // extend previous subsequence
dp[i][j-1],                          // skip nums2[j]
dp[i-1][j]                           // skip nums1[i]
)

````

---

##  Implementation (Java)

```java
class Solution {
    public int maxDotProduct(int[] nums1, int[] nums2) {
        int n = nums1.length;
        int m = nums2.length;
        int[][] dp = new int[n][m];

        dp[0][0] = nums1[0] * nums2[0];

        for (int j = 1; j < m; j++) {
            dp[0][j] = Math.max(dp[0][j - 1], nums1[0] * nums2[j]);
        }

        for (int i = 1; i < n; i++) {
            dp[i][0] = Math.max(dp[i - 1][0], nums1[i] * nums2[0]);
        }

        for (int i = 1; i < n; i++) {
            for (int j = 1; j < m; j++) {
                dp[i][j] = Math.max(
                    nums1[i] * nums2[j],
                    Math.max(
                        nums1[i] * nums2[j] + dp[i - 1][j - 1],
                        Math.max(dp[i][j - 1], dp[i - 1][j])
                    )
                );
            }
        }

        return dp[n - 1][m - 1];
    }
}
````

---

## ⏱️ Complexity Analysis

* **Time Complexity:** `O(n * m)`
* **Space Complexity:** `O(n * m)`

where `n` and `m` are the lengths of `nums1` and `nums2`.
