# 1143. Longest Common Subsequence
[1143. Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/)

<img width="935" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/e03ff038-9505-4f9d-b125-1729fa8852fd">
<img width="1252" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/70f1d601-bf0e-438f-8b98-315d235a189f">


```kotlin
/**
 * 1143. Longest Common Subsequence
 * 
 * 
 * dp[i][j] = 1 + dp[i - 1][j - 1]
 * এর মানে হচ্ছে এখন যে দুইটা char টার মিললো,
 * এই দুইটা বাদে আগে সর্বোচ্চ কত গুলো char টার মিলে ছিলো,
 * তার সাথে বর্তমানে যেইটা মিলে আছে তার 1 যোগ করে বর্তমান ঘরে রেখে দিবো।
 *
 *
 * dp[i - 1][j] এর মানে হচ্ছে s1 এর char টা বাদ দেওয়া।
 * dp[i][j - 1] এর মানে হচ্ছে s2 এর char টা বাদ দেওয়া।
 * কিন্তু আমরা সেইটা কে রাখবো যেটা আমাদের বড় result দিবে। তাই
 * dp[i][j] = maxOf(dp[i - 1][j], dp[i][j - 1])
 *
 */
 fun longestCommonSubsequence(text1: String, text2: String): Int {
    val rows = text1.length
    val cols = text2.length
    val dp = Array(rows + 1){ IntArray(cols + 1)}

    for (row in 0..rows){
        for (col in 0..cols){
            if (row == 0 || col == 0) dp[row][col] = 0
            else if (text1[row - 1] == text2[col - 1]){
                /**
                 * dp[row][col] = 1 + dp[row - 1][col - 1]
                 * এর মানে হচ্ছে এখন যে দুইটা char টার মিললো,
                 * এই দুইটা বাদে আগে সর্বোচ্চ কত গুলো char টার মিলে ছিলো,
                 * তার সাথে বর্তমানে যেইটা মিলে আছে তার 1 যোগ করে বর্তমান ঘরে রেখে দিবো।
                 */
                dp[row][col] = 1 + dp[row - 1][col - 1]
            }else{
                /**
                 * dp[row - 1][col] এর মানে হচ্ছে s1 এর char টা বাদ দেওয়া।
                 * dp[row][col - 1] এর মানে হচ্ছে s2 এর char টা বাদ দেওয়া।
                 * কিন্তু আমরা সেইটা কে রাখবো যেটা আমাদের বড় result দিবে।
                 * এবং বড় result সেই দিবে যে আগের বার মিলে ছিলো। তাই,
                 * dp[row][col] = maxOf(dp[row - 1][col], dp[row][col - 1])
                 */
                dp[row][col] = maxOf(dp[row - 1][col], dp[row][col - 1])
            }
        }
    }
    return dp[rows][cols]
}


fun main() {
    val text1 = "ace"
    val text2 = "abcde"
    println("Length of longest common subsequence: ${longestCommonSubsequence(text1, text2)}") // Output: 3
}
```