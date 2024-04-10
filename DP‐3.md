# Part 1
<img width="1105" alt="1" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/ae053037-23f5-4f83-8126-c3dda36e3989">
<img width="989" alt="2" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/04562f58-aeed-4f38-b249-3e0ff1b50177">
<img width="1233" alt="3" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/3174eab9-8567-49b5-963c-e398f9928628">
<img width="1239" alt="4" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/4778cd04-5da8-4ba8-90e6-48e720febb26">
<img width="1195" alt="5" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/39c49ab3-57db-4415-a55e-7bc6fa65bedb">
<img width="1210" alt="6" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/101d9d32-d4b6-4803-9ef6-2a1cc5b37ab1">
<img width="1253" alt="7" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/e1090fa5-1c75-4a71-b906-5dc275267252">
<img width="1132" alt="8" src="https://github.com/anwarseu/ProblemSolving/assets/16984558/ee8f5c2c-21e2-4cb1-ae77-223e7e2df75e">

```kotlin

/**
 * 322. Coin Change | Dynamic Problem
 */
fun coinChange(coins: IntArray, amount: Int): Int {
    // Create a 2D array to store the minimum number of coins needed for each amount using each coin denomination
    val dp = Array(coins.size + 1) { IntArray(amount + 1) }

    // Base case: 0 coins needed to make up amount 0
    for (i in 0..coins.size) {
        dp[i][0] = 0
    }

    // Initialize the first row to infinity (except for dp[0][0])
    for (j in 1..amount) {
        dp[0][j] = Int.MAX_VALUE
    }

    // Populate the DP table
    for (i in 1..coins.size) {
        for (j in 1..amount) {
            dp[i][j] = dp[i - 1][j] // Start with the value from the row above

            if (coins[i - 1] <= j) {
                // If using the current coin reduces the number of coins needed for the current amount, update dp[i][j]
                dp[i][j] = minOf(dp[i][j], dp[i][j - coins[i - 1]] + 1)
            }
        }
    }

    return if (dp[coins.size][amount] == Int.MAX_VALUE) -1 else dp[coins.size][amount]
}

fun main() {
    val coins = intArrayOf(1, 2, 5)
    val amount = 11
    println("Minimum number of coins needed: ${coinChange(coins, amount)}") // Output: 3 (11 = 5 + 5 + 1)
}
```