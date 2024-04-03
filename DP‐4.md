# Rod Cutting | DP
<img width="1090" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/3f3e72d9-23e6-471a-b557-2bbec5a1b1a4">
<img width="1221" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/789a2ed5-c617-4488-b303-452a61188ee4">
<img width="1249" alt="3" src="https://github.com/anwarseu/DP-PS/assets/16984558/f60742cc-8aeb-43b3-a6f3-e0a39beaa962">
<img width="1244" alt="4" src="https://github.com/anwarseu/DP-PS/assets/16984558/7b15090f-e159-4932-8881-1cbcb785da2a">
<img width="1230" alt="5" src="https://github.com/anwarseu/DP-PS/assets/16984558/324b1269-1100-4955-9a07-8427691d3d13">
<img width="1167" alt="6" src="https://github.com/anwarseu/DP-PS/assets/16984558/6b470acf-2b10-4c42-bd98-632c47681761">
<img width="1188" alt="7" src="https://github.com/anwarseu/DP-PS/assets/16984558/4159c60c-8198-49ba-a126-708980f20f2c">
<img width="1095" alt="8" src="https://github.com/anwarseu/DP-PS/assets/16984558/452f1e01-cf14-4139-bd6b-3842265de52c">

```kotlin
/**
 * Rod Cutting | DP
 */
fun maxProfit(lengths: IntArray, values: IntArray, n: Int): Int {
    val dp = Array(lengths.size + 1) { IntArray(n + 1) }

    // Base case initialization
    for (i in 0..lengths.size) {
        dp[i][0] = 0
    }

    // Fill the dp table
    for (i in 1..lengths.size) {
        for (j in 1..n) {
            dp[i][j] = dp[i - 1][j] // if we don't cut the rod of length i
            if (lengths[i - 1] <= j) {
                dp[i][j] = maxOf(dp[i][j], values[i - 1] + dp[i][j - lengths[i - 1]]) // if we cut the rod of length i
            }
        }
    }

    return dp[lengths.size][n]
}

fun main() {
    val lengths = intArrayOf(1, 2, 3, 4, 5, 6, 7, 8)
    val values = intArrayOf(1, 5, 8, 9, 10, 17, 17, 20)
    val n = 8
    println("Maximum profit: ${maxProfit(lengths, values, n)}")
}
```


