# 97. Interleaving String
[97. Interleaving String](https://leetcode.com/problems/interleaving-string/description/)
<img width="1166" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/193a075a-33f9-432b-bd99-ed5ea89a8e45">
<img width="1238" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/f0cef77d-1027-4daf-b64d-9085c68c5207">
<img width="1246" alt="3" src="https://github.com/anwarseu/DP-PS/assets/16984558/db19360a-128f-4f7d-9583-fb9465c3880d">
<img width="1252" alt="4" src="https://github.com/anwarseu/DP-PS/assets/16984558/12feb01e-c5bf-4f0c-b78f-f317c0bc35cc">
<img width="1243" alt="5" src="https://github.com/anwarseu/DP-PS/assets/16984558/b3d29755-be36-4162-b92e-e0461c2c280a">
<img width="1254" alt="6" src="https://github.com/anwarseu/DP-PS/assets/16984558/32158b75-182a-4578-9aff-358a66fb0a66">
<img width="1244" alt="7" src="https://github.com/anwarseu/DP-PS/assets/16984558/b6ed005e-c1c4-4678-bc37-724f17e3fcc1">
<img width="1188" alt="8" src="https://github.com/anwarseu/DP-PS/assets/16984558/9c3438aa-1e8b-4076-9f9e-b19295c0d2b4">

```kotlin
fun isInterleave(A: String, B: String, C: String): Boolean {
    if (A.length + B.length != C.length) return false
    
    val dp = Array(A.length + 1) { BooleanArray(B.length + 1) }
    dp[0][0] = true
    
    // Initialize dp for first column
    for (i in 1..A.length) {
        dp[i][0] = dp[i-1][0] && A[i-1] == C[i-1]
    }
    
    // Initialize dp for first row
    for (j in 1..B.length) {
        dp[0][j] = dp[0][j-1] && B[j-1] == C[j-1]
    }
    
    // Fill the dp table
    for (i in 1..A.length) {
        for (j in 1..B.length) {
            dp[i][j] = (dp[i-1][j] && A[i-1] == C[i+j-1]) || (dp[i][j-1] && B[j-1] == C[i+j-1])
        }
    }
    
    return dp[A.length][B.length]
}

// Example usage
fun main() {
    val A = "aabcc"
    val B = "dbbca"
    val C1 = "aadbbcbcac"
    val C2 = "aadbbbaccc"
    
    println(isInterleave(A, B, C1)) // true
    println(isInterleave(A, B, C2)) // false
}
```