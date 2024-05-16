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
fun longestCommonSubsequence(X: String, Y: String): Array<Array<Int>> {
    val m = X.length
    val n = Y.length
    val dp = Array(m + 1) { Array(n + 1) { 0 } }

    for (i in 1..m) {
        for (j in 1..n) {
            dp[i][j] = if (X[i - 1] == Y[j - 1]) {
                dp[i - 1][j - 1] + 1
            } else {
                maxOf(dp[i - 1][j], dp[i][j - 1])
            }
        }
    }

    return dp
}

fun shortestCommonSupersequence(X: String, Y: String): String {
    val dp = longestCommonSubsequence(X, Y)
    val m = X.length
    val n = Y.length
    val scs = StringBuilder()
    var i = m
    var j = n

    // Traverse the dp array to construct the SCS
    while (i > 0 && j > 0) {
        when {
            X[i - 1] == Y[j - 1] -> {
                scs.append(X[i - 1])
                i--
                j--
            }
            dp[i - 1][j] > dp[i][j - 1] -> {
                scs.append(X[i - 1])
                i--
            }
            else -> {
                scs.append(Y[j - 1])
                j--
            }
        }
    }

    // Add remaining characters of X
    while (i > 0) {
        scs.append(X[i - 1])
        i--
    }

    // Add remaining characters of Y
    while (j > 0) {
        scs.append(Y[j - 1])
        j--
    }

    return scs.reverse().toString()
}

// Example usage
fun main() {
    val X = "AGGTAB"
    val Y = "GXTXAYB"
    println("Shortest Common Supersequence: ${shortestCommonSupersequence(X, Y)}")
}
```