## Leetcode Contest 115

先说成绩： `460 / 3055`。 比赛前半小时还没进入状态。提交完两题之后，后两题也无能为力。开始研究榜单，要进入前200的话，需要快速的过掉3题至少。




### [Check Completeness of a Binary Tree](https://leetcode.com/problems/check-completeness-of-a-binary-tree/description/)

```
提交次数： 1/2
```
考察一棵树是否是完整二叉树，纯大学数据结构课的课后题。这里我做的算复杂了，用bfs按层级遍历打印节点index，最后判断是否是连续的。

### [Prison Cells After N Days](https://leetcode.com/problems/check-completeness-of-a-binary-tree/description/)
```
提交次数： 1/1
```
看了一下数据规模，10的9次方。纯模拟的话必定超时，这里我直觉感觉是有存在循环节的，所以打印了一下，发现循环节是14。
即无论初始状态是什么，14天之后一定会演化回到初始状态。所以取余一下，就是常数级别了

### [Regions Cut By Slashes](https://leetcode.com/problems/regions-cut-by-slashes/description/)
```
提交次数： 0/0
```
看到题目，我是一脸懵逼。感觉是 图论？ 但又不好构图。 赛后看别人提交发现是 并查集。。。

### [Delete Columns to Make Sorted III](https://leetcode.com/problems/delete-columns-to-make-sorted-iii/description/)

```
提交次数： 0/0
```
又又是 Delete Columns， 话说我II还没做出来，上次II的题意消化了半天。 这次看了感觉是DP，没有任何想法。



