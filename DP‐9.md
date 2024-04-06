# 169. Majority Element

[169. Majority Element](https://leetcode.com/problems/majority-element/)

<img width="1104" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/b6478b56-649b-4e1a-a554-b432da5c5be3">
<img width="1235" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/0c9b7f52-d0b2-4123-bf4c-e98b990ed5d1">
<img width="1233" alt="3" src="https://github.com/anwarseu/DP-PS/assets/16984558/3a3e8c5b-37d1-42ee-be42-ea3cffccbdc1">
<img width="1004" alt="4" src="https://github.com/anwarseu/DP-PS/assets/16984558/fad89be8-1414-45fe-a920-aca5e543c122">
<img width="1236" alt="5" src="https://github.com/anwarseu/DP-PS/assets/16984558/689c8f05-471b-4ce7-8397-bdffb2d8ace7">
<img width="1253" alt="6" src="https://github.com/anwarseu/DP-PS/assets/16984558/d94c89dc-b662-4c63-aeac-0f2690037579">

```kotlin
/**
 * 169. Majority Element
 */
fun maxUncrossedLines(nums1: IntArray, nums2: IntArray): Int {
    val m = nums1.size
    val n = nums2.size
    val dp = Array(m + 1) { IntArray(n + 1) }

    // Fill the dp table
    for (i in 0..<m) {
        for (j in 0..<n) {
            if (i == 0 || j == 0){
                dp[i][j] = 0
            }else if (nums1[i - 1] == nums2[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1]
            } else {
                dp[i][j] = maxOf(dp[i - 1][j], dp[i][j - 1])
            }
        }
    }

    return dp[m][n]
}

fun main() {
    val nums1 = intArrayOf(1, 4, 2)
    val nums2 = intArrayOf(1, 2, 4)
    println("Maximum number of uncrossed lines: ${maxUncrossedLines(nums1, nums2)}")
}
```