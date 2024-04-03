**dp[item position][weight/sum]** Similar to -> **dp[n][w]**
***

**dp[i - 1][j]** : আগের Row কিন্তু same/একই Column
***

**dp[i][j - 1]** : আগের Column কিন্তু same/একই Row 
***

**dp[i - 1][j - items[i - 1]** : আগের row, বর্তমান column এর weight/sum থেকে বর্তমান item কে বাদ দিলে যেই column হয়, সেই column কে নির্দেশ করে। 