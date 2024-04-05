# 1143. Longest Common Subsequence
[1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)

<img width="935" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/e03ff038-9505-4f9d-b125-1729fa8852fd">
<img width="1252" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/70f1d601-bf0e-438f-8b98-315d235a189f">


```kotlin
/**
 * 1143. Longest Common Subsequence
 */
fun longestCommonSubsequence(text1: String, text2: String): Int {
        val m = text1.length
        val n = text2.length
        val dp = Array(m + 1) { IntArray(n + 1) }

        for (i in 0..m) {
            for (j in 0..n) {
                if (i == 0 || j == 0) {
                    dp[i][j] = 0
                } else if (text1[i - 1] == text2[j - 1]) {
                    dp[i][j] = 1 + dp[i - 1][j - 1]
                } else {
                    dp[i][j] = maxOf(dp[i - 1][j], dp[i][j - 1])
                }
            }
        }

        return dp[m][n]
    }

fun main() {
    val text1 = "abcde"
    val text2 = "ace"
    println("Length of longest common subsequence: ${longestCommonSubsequence(text1, text2)}")
}
```