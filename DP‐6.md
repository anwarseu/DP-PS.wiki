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
/**
 * 97. Interleaving String
 */
fun isInterleave(s1: String, s2: String, s3: String): Boolean {
    if (s1.length + s2.length != s3.length) {
        return false
    }

    // Memoization map to store the results of subproblems
    val memo = mutableMapOf<Pair<Int, Int>, Boolean>()

    // Helper function to perform the recursion with memoization
    fun helper(i: Int, j: Int, k: Int): Boolean {
        // If the memoization map contains the result, return it
        val key = Pair(i, j)
        if (key in memo) return memo[key]!!

        // Base case: if all strings are exhausted
        if (k == s3.length) {
            return true
        }

        // Check if the current characters of s1 or s2 match the current character of s3
        val matchS1 = i < s1.length && s1[i] == s3[k] && helper(i + 1, j, k + 1)
        val matchS2 = j < s2.length && s2[j] == s3[k] && helper(i, j + 1, k + 1)

        // Store the result in the memoization map
        val result = matchS1 || matchS2
        memo[key] = result
        return result
    }

    // Start the recursion from the beginning of all strings
    return helper(0, 0, 0)
}

fun main() {
    val s1 = "aabcc"
    val s2 = "dbbca"
    val s3 = "aadbbcbcac"

    val result = isInterleave(s1, s2, s3)
    println("Is \"$s3\" an interleaving of \"$s1\" and \"$s2\"? $result")

    // Additional test cases
    val s4 = "aadbbbaccc"
    val result2 = isInterleave(s1, s2, s4)
    println("Is \"$s4\" an interleaving of \"$s1\" and \"$s2\"? $result2")
}
```