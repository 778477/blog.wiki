状态压缩DP


|OJ|Problem NO|State|Source Code|
|:-:|:-:|:-:|:-:|
|PKU|[1185](http://poj.org/problem?id=1185)|done|[code](http://poj.org/showsource?solution_id=21333648)|
|PKU|[2241](http://poj.org/problem?id=2241)|TODO|
|PKU|[2288](http://poj.org/problem?id=2288)|TODO|
|PKU|[2817](http://poj.org/problem?id=2817)|TODO|
|PKU|[3311](http://poj.org/problem?id=3311)|TODO|
|PKU|[2836](http://poj.org/problem?id=2836)|TODO|
|PKU|[3420](http://poj.org/problem?id=3420)|TODO|

## 1185
有题意可知，当前`row[i]`状态依赖`row[i-1]`和`row[i-2]`。即状态转移方程是
```
dp[i][state_i][state_i-1] = max(dp[i][state_i][state_i-1], dp[i-1][state_i-1][state_i-2] + __builtin_popcount(state_i))
```
需要注意的是，`M<=10`如果直接展开`statei`的话，大概是`1<<10`。空间复杂度是`2^20`是会爆内存的。实际上真正的有效状态最多有`60`。这个数字可以结合左右相邻不能小于2的条件得出。即空间可以压缩成`dp[100][60][60]`，使得转移方程可以在内存中运行计算。
