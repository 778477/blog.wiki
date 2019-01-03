# 并查集

之前对并查集也有所了解，但没有深入掌握，所以在之前的比赛中吃了不少亏。这里做一下重新学习的记录

这里摘录一下维基百科上对 并查集 数据结构的定义：
> 在计算机科学中，并查集是一种树型的数据结构，用于处理一些不交集（Disjoint Sets）的合并及查询问题。有一个联合-查找算法（union-find algorithm）定义了两个用于此数据结构的操作：

> Find：确定元素属于哪一个子集。它可以被用来确定两个元素是否属于同一子集。

> Union：将两个子集合并成同一个集合。


因为数据结构的特性，也常用来查询无向图的连通性。加上路径压缩的优化，会比使用深度优先搜索或广度优先搜索这种图的遍历算法要来的快一些。



```C++
class UFS{
    public:
        vector<int> parent,sz;
        int count, maxSize;

    UFS(int n = 0){
        parent = vector<int>(n);
        sz = vector<int>(n, 1);
        for(auto i=0;i<n;++i) parent[i] = i;
        maxSize = n > 0 ? 1 : 0;
    }

    int find(int p){
        while(p != parent[p]){
            p = parent[p];
            /**
            优化1：
            查询时，顺带更新父节点，路径压缩。
            */
            parent[p] = parent[parent[p]]; 
        }
        return parent[p];
    }

    void union(int p, int q){
        int a = find(p);
        int b = find(q);
        if(a == b) return ;
        --count;
        /**
        优化点 2：
        使用sz 维护，根节点的集合深度，合并时 小树挂在大树下。避免查询退化
        */
        if(sz[a] < sz[b]){
            sz[b] += sz[a];
            parent[a] = b;
            maxSize = max(maxSize, sz[b]);
        } else {
            sz[a] += sz[b];
            parent[b] = a;

        }

    }
};
```

上面👆就是一个优化版本的`Union Find Set`算法模板了。


# Shoot All Union Find Problem
下面是`Leetcode`平台关于并查集的题目

### [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)

针对连续相邻做合并，最后 最长连续序列长度就是 最大根节点的深度。
注意使用`unordered_map`去重。 也符合题目要求的O(n)时间复杂度



```C++
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        UFS ufs(nums.size());
        unordered_map<int, int> idx;
        
        for(auto i = 0; i<nums.size(); ++i){
            if(idx.find(nums[i]) == idx.end()){
                idx[nums[i]] = i;
            }
            
            if(idx.find(nums[i] - 1) != idx.end()){
                ufs.merge(idx[nums[i]], idx[nums[i] - 1]);
            }
            
            if(idx.find(nums[i] + 1) != idx.end()){
                ufs.merge(idx[nums[i]], idx[nums[i] + 1]);
            }
        }
        
        return ufs.maxSize;
    }
};
```

### [130. Surrounded Regions](https://leetcode.com/problems/surrounded-regions/)
根据题意，未和边界联通的`O`点将为被`X`填充。 因此是点到边界的连通性。 可以使用并查集做边界到点的合并，最终遍历查询`O`是否和边界连通。

使用深搜或广搜也是可以的。

**其实所有的并查集问题，都可以使用搜索来解决。 只是时间效率上未必最优**


### [200. Number of Islands](https://leetcode.com/problems/number-of-islands)


### [547. Friend Circles](https://leetcode.com/problems/friend-circles/)


### [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/)

### [685. Redundant Connection II](https://leetcode.com/problems/redundant-connection-ii/)

### [721. Accounts Merge](https://leetcode.com/problems/accounts-merge/)

### [765. Couples Holding Hands](https://leetcode.com/problems/couples-holding-hands/)

### [778. Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/)

### [803. Bricks Falling When Hit](https://leetcode.com/problems/bricks-falling-when-hit/)

### [839. Similar String Groups](https://leetcode.com/problems/similar-string-groups/)

### [924. Minimize Malware Spread](https://leetcode.com/problems/minimize-malware-spread/)


### [928. Minimize Malware Spread II](https://leetcode.com/problems/minimize-malware-spread-ii/)


### [947. Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)


### [952. Largest Component Size by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/)

### [959. Regions Cut By Slashes](https://leetcode.com/problems/regions-cut-by-slashes/description/)

这题难点在于，你想不到这是一个并查集问题。甚至毫无头绪，不得不说这个题出得挺新颖的。 看下面的构图就明白了：

![解构](https://i.loli.net/2018/12/20/5c1b3cfd6c7b9.jpg)

一个单元格，内部按照`'/''\'`可以划分为4块区域，对应相邻的区域可以计算连通性。就是并查集问题了！
```C++
class Solution {
public:
    int find(vector<int>& parent, int p){
        while(parent[p] != p){
            p = parent[p];
            parent[p] = parent[parent[p]];
        }
        return parent[p];
    }
    void merge(vector<int>& parent, int p, int q){
        int a = find(parent, p);
        int b = find(parent, q);
        if(a == b) return;
        parent[a] = b;
    }
    int regionsBySlashes(vector<string>& grid) {
        int ans = 0;
        vector<int> parent(grid.size()*grid.size()*4, 0);
        iota(parent.begin(), parent.end(), 0);
        
        
        for(auto i=0; i<grid.size(); ++i){
            for(auto j=0;j<grid[i].length(); ++j){
                
                if(j + 1 < grid[i].length()){
                    merge(parent, 4*(i*grid.size() + j) + 2, 4*(i*grid.size() + j + 1) + 0);
                }
                
                if(i + 1 < grid.size()){
                    merge(parent, 4*(i*grid.size() + j) + 3, 4*((i+1)*grid.size() + j) + 1);
                }
                
                if(grid[i][j] == ' '){
                    merge(parent, 4*(i*grid.size() + j) + 0, 4*(i*grid.size() + j) + 1);
                    merge(parent, 4*(i*grid.size() + j) + 1, 4*(i*grid.size() + j) + 2);
                    merge(parent, 4*(i*grid.size() + j) + 2, 4*(i*grid.size() + j) + 3);
                } else if(grid[i][j] == '/'){
                    merge(parent, 4*(i*grid.size() + j) + 0, 4*(i*grid.size() + j) + 1);
                    merge(parent, 4*(i*grid.size() + j) + 2, 4*(i*grid.size() + j) + 3);
                } else {
                    merge(parent, 4*(i*grid.size() + j) + 1, 4*(i*grid.size() + j) + 2);
                    merge(parent, 4*(i*grid.size() + j) + 0, 4*(i*grid.size() + j) + 3);
                }
            }
        }
        
        for(auto i=0;i<parent.size();++i){
            if(i == find(parent, i)) ++ans;
        }
        
        return ans;
    }
};
```
