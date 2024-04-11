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
    // Lengths of the input strings
    val m = str1.length
    val n = str2.length

    // Initialize a 2D array to store the lengths of the common supersequences
    val dp = Array(m + 1) { IntArray(n + 1) }

    // Fill the dp array using bottom-up dynamic programming approach
    for (i in 0..m) {
        for (j in 0..n) {
            // If one of the strings is empty, the length of common supersequence
            // is the length of the other string
            if (i == 0) {
                dp[i][j] = j
            } else if (j == 0) {
                dp[i][j] = i
            }
            // If the characters at current positions match,
            // take one character from both strings and add 1 to the length of common supersequence
            else if (str1[i - 1] == str2[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1]
            }
            // If the characters don't match, take the minimum of
            // (length of supersequence by excluding current character of str1) and
            // (length of supersequence by excluding current character of str2)
            else {
                dp[i][j] = 1 + minOf(dp[i - 1][j], dp[i][j - 1])
            }
        }
    }

    // Reconstruct the shortest common supersequence
    var i = m
    var j = n
    var supersequence = ""
    while (i > 0 && j > 0) {
        // If characters are equal, add one of them to the supersequence
        if (str1[i - 1] == str2[j - 1]) {
            supersequence = str1[i - 1] + supersequence
            i--
            j--
        }
        // If the character from str1 contributes to supersequence, move upwards
        else if (dp[i - 1][j] < dp[i][j - 1]) {
            supersequence = str1[i - 1] + supersequence
            i--
        }
        // If the character from str2 contributes to supersequence, move to the left
        else {
            supersequence = str2[j - 1] + supersequence
            j--
        }
    }

    // Add remaining characters from str1 and str2 to the supersequence
    while (i > 0) {
        supersequence = str1[i - 1] + supersequence
        i--
    }
    while (j > 0) {
        supersequence = str2[j - 1] + supersequence
        j--
    }

    return supersequence
}

fun main() {
    val str1 = "abac"
    val str2 = "cab"
    println("Shortest common supersequence of $str1 and $str2 is: ${shortestCommonSupersequence(str1, str2)}")
}
```