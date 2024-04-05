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
class Solution {
    fun isInterleave(s1: String, s2: String, s3: String): Boolean {
        if (s1.length + s2.length != s3.length) return false
        val memo = Array(s1.length + 1) { BooleanArray(s2.length + 1) }
        return isInterleaveHelper(s1, 0, s2, 0, s3, 0, memo)
    }

    private fun isInterleaveHelper(s1: String, i: Int, s2: String, j: Int, s3: String, k: Int, memo: Array<BooleanArray>): Boolean {
        if (i == s1.length && j == s2.length && k == s3.length) return true
        if (k == s3.length) return false
        if (memo[i][j]) return false

        var valid = false
        if (i < s1.length && s1[i] == s3[k])
            valid = valid or isInterleaveHelper(s1, i + 1, s2, j, s3, k + 1, memo)
        if (j < s2.length && s2[j] == s3[k])
            valid = valid or isInterleaveHelper(s1, i, s2, j + 1, s3, k + 1, memo)

        memo[i][j] = true
        return valid
    }
}

fun main() {
    val solution = Solution()
    val s1 = "aabcc"
    val s2 = "dbbca"
    val s3 = "aadbbcbcac"
    println("Is interleaving: ${solution.isInterleave(s1, s2, s3)}")
}
```