Leetcode Contest 119 解题报告：

## [973. K Closest Points to Origin](https://leetcode.com/contest/weekly-contest-119/problems/k-closest-points-to-origin/)
给一组平面上的点，求离原点(0，0)最近的前k个点。类似的还有3D版本。

这里直接sort，就可以了。 也可以维护一个容量为k的堆。
时间复杂度为 N(logN) N为points的长度 10000
```C++
class Solution {
public:
    int dis(vector<int> p){
        return p[0]*p[0] + p[1]*p[1];
    }
    
    vector<vector<int>> kClosest(vector<vector<int>>& points, int K) {
        sort(points.begin(), points.end(), [&](const vector<int>& a, vector<int>& b){
            return dis(a) < dis(b);
        });
    
    
        vector<vector<int>> ans;
        for(int i=0;i<K;++i){
            ans.push_back(points[i]);
        }
        return ans;
    }
};
```

## [976. Largest Perimeter Triangle](https://leetcode.com/contest/weekly-contest-119/problems/largest-perimeter-triangle/)
给一组三角形的长度，求可组成三角形的最大周长。
这里有个初中数学定理： 三角形任意两边之后大于第三边，即最长边小于另两边之和
直接排序，暴力枚举

```C++
// a + b > c
// max(a+b+c)
class Solution {
public:
    int largestPerimeter(vector<int>& A) {
        sort(A.begin(),A.end());
        
        
        for(int i = A.size()-1; i>1; i-=1){
            if(A[i-2] + A[i-1] > A[i]) return A[i-2]+A[i-1]+A[i];
        }
        
        return 0;
    }
};
```


## [974. Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/description/)

给定一个整数数组，求连续子数组之和能整出K的个数。
这里我计算了前缀和，但枚举了子数组的情况，时间复杂度是 1/2(N^2)。
题目里N是30000，计算次数大概是4亿次，超时了。 

因为题目只要个数，所以枚举了子数组的情况必然是多余的
注意到存在这样的性质：
 如果存在 sum(0,i) mod K == sum(0,j) mod K 则sum(i+1,j)是可以整除K的。 
注意负数的处理。
```C++
class Solution {
public:
    int subarraysDivByK(vector<int>& A, int K) {
        unordered_map<int, int> cnt;
        int ans = 0, sum = 0;
        cnt[0] = 1;
        for(int a:A){
            sum = (sum + a) % K;
            if(sum < 0) sum += K;
            ans += cnt[sum];
            ++cnt[sum];
        }
        
        return ans;
    }
};
```

## [975. Odd Even Jump](https://leetcode.com/problems/odd-even-jump/description/)

比赛的时候，我没有读懂题意，样例理解起来都感觉是错的了。。看解题报告才知道，这里的奇偶跳是指的次数，而不是下一跳的index奇偶。

可以倒推index是否是 `good index`。 
样例的倒推:
[10,13,12,14,15]

 15(终点) 不管是奇数步 还是偶数步 都是`good index`

 14 奇数步可以到达 15， 偶数步无效。  `good index`

 12 奇数步到达 14，接着要看14的偶数步。  12的偶数步无效

 13 奇数步到达 14，接着要看14的偶数步。  13的偶数步无效

 10 奇数步到达 12，接着要看12的偶数步。  10的偶数步无效(不存在小于等于10)

由此可以发现，需要维护一个有序的数组，方便可以二分查找。我们还需要对值的下标做标记，标记该index的奇偶步是否是 `Good index`。

```C++

class Solution {
public:
    int oddEvenJumps(vector<int>& A) {
        vector<bool> odd = vector<bool>(A.size(), false);
        vector<bool> even = vector<bool>(A.size(), false);
        int n = A.size() - 1;
        odd[n] = even[n] = true;
        int ans = 1;
        unordered_map<int,int> mp;
        set<int> st;
        st.insert(A.back());
        mp[A.back()] = n;
        
        for(int i=n-1; i>-1; --i){
            auto oddIdx = st.lower_bound(A[i]);
            if(oddIdx != st.end() && mp.find(*oddIdx) != mp.end()){
                odd[i] = even[mp[*oddIdx]];
                ans = ans + (odd[i] ? 1 : 0);
            }
            
            auto evenIdx = st.lower_bound(A[i]);
            if(*evenIdx != A[i] && evenIdx != st.begin()){
                evenIdx = prev(evenIdx);
            }
            if(*evenIdx <= A[i] && mp.find(*evenIdx) != mp.end()){
                even[i] = odd[mp[*evenIdx]];
            }
            
            if(st.find(A[i]) == st.end()){
                st.insert(A[i]);
            }
            mp[A[i]] = i;
        }
        return ans;
    }
};

```
