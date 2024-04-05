# 1092. Shortest Common Supersequence 
[1092. Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence/)

<img width="1233" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/058b6b53-2c9e-492f-9e32-815aa105f2ba">
<img width="1248" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/c1022404-891f-4b08-a9e2-b8dbed8f2960">
<img width="1196" alt="3" src="https://github.com/anwarseu/DP-PS/assets/16984558/8c27b844-a0d8-44d5-8211-c5d2c7d0e400">
<img width="1218" alt="4" src="https://github.com/anwarseu/DP-PS/assets/16984558/673d830c-df68-4937-a72c-7723484fd7b4">
<img width="1166" alt="5" src="https://github.com/anwarseu/DP-PS/assets/16984558/f5f3fc2b-8a5a-42d3-b908-3d47ffb1abef">


```kotlin
/**
 * 1092. Shortest Common Supersequence 
 */
fun shortestCommonSupersequence(str1: String, str2: String): String {
        val lcs = longestCommonSubsequence(str1, str2)
        var i = 0
        var j = 0
        var result = ""
        for (c in lcs) {
            while (str1[i] != c) {
                result += str1[i++]
            }
            while (str2[j] != c) {
                result += str2[j++]
            }
            result += c
            i++
            j++
        }
        return result + str1.substring(i) + str2.substring(j)
    }

private fun longestCommonSubsequence(text1: String, text2: String): String {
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

        var i = m
        var j = n
        val sb = StringBuilder()
        while (i > 0 && j > 0) {
            if (text1[i - 1] == text2[j - 1]) {
                sb.append(text1[i - 1])
                i--
                j--
            } else if (dp[i - 1][j] > dp[i][j - 1]) {
                sb.append(text1[i - 1])
                i--
            } else {
                sb.append(text2[j - 1])
                j--
            }
        }
        while (i > 0) {
            sb.append(text1[i - 1])
            i--
        }
        while (j > 0) {
            sb.append(text2[j - 1])
            j--
        }
        return sb.reverse().toString()
    }

fun main() {
    val str1 = "abac"
    val str2 = "cab"
    println("Shortest Common Supersequence: ${shortestCommonSupersequence(str1, str2)}")
}
```