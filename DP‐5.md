# 1658. Minimum Operations to Reduce X to Zero
[1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/)

<img width="1175" alt="1" src="https://github.com/anwarseu/DP-PS/assets/16984558/4e5ab530-8050-413a-b625-1a0267876063">
<img width="1209" alt="2" src="https://github.com/anwarseu/DP-PS/assets/16984558/1b17c8bc-6beb-4f7c-bf88-d8fd53e6eec4">
<img width="1252" alt="3" src="https://github.com/anwarseu/DP-PS/assets/16984558/827d4ad3-a213-43b8-a650-9383bfd6dbec">
<img width="1243" alt="4" src="https://github.com/anwarseu/DP-PS/assets/16984558/f12c91b4-e6be-47cf-8ec4-344ad7eb0ba3">
<img width="1236" alt="5" src="https://github.com/anwarseu/DP-PS/assets/16984558/88e6685c-a075-40cd-992b-4eaa781ed905">

```kotlin
class Solution {
    fun minOperations(nums: IntArray, x: Int): Int {
        val target = nums.sum() - x
        val memo = mutableMapOf<Pair<Int, Int>, Int>()
        val minOps = minOpsToReduce(nums, target, 0, nums.size - 1, memo)
        return if (minOps == Int.MAX_VALUE) -1 else minOps
    }

    private fun minOpsToReduce(nums: IntArray, target: Int, left: Int, right: Int, memo: MutableMap<Pair<Int, Int>, Int>): Int {
        if (target == 0) return 0
        if (left > right || target < 0) return Int.MAX_VALUE
        val key = Pair(left, right)
        if (key in memo) return memo[key]!!

        val leftOps = minOpsToReduce(nums, target - nums[left], left + 1, right, memo)
        val rightOps = minOpsToReduce(nums, target - nums[right], left, right - 1, memo)

        val minOps = 1 + minOf(leftOps, rightOps)
        memo[key] = minOps
        return minOps
    }
}

fun main() {
    val solution = Solution()
    val nums = intArrayOf(1, 1, 4, 2, 3)
    val x = 5
    println("Minimum operations: ${solution.minOperations(nums, x)}")
}
```
