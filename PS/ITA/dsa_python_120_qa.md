# Data Structures & Algorithms in Python (120) — Copy-Paste Friendly

> Focused Q&A + ready-to-use templates. Each topic has complexity + patterns.

---

## Big‑O & Patterns

Q1. What’s the time/space of common operations (dict/set/list/heap)?
Answer:
- dict/set average: lookup/insert/delete O(1); worst O(n). list: index O(1), insert/delete middle O(n). heap push/pop O(log n).

---

Q2. Patterns to memorize?
Answer:
- Sliding window, Two pointers, Fast/slow pointers, Prefix sums, Binary search, Monotonic stack/queue, Greedy, Heap/k-way merge, BFS/DFS, Backtracking, Union-Find, Trie, Topological sort, DP (1D/2D/Knapsack/Intervals), Bitmask DP.

---

## Arrays & Strings

Q3. Reverse words in a string in-place ideas?
Answer:
- Convert to list, reverse segments; or split/join (O(n) extra).

```py
def reverse_words(s: str) -> str:
    return " ".join(reversed(s.split()))
```

---

Q4. Longest substring without repeating chars (sliding window).
Answer:
```py
def length_of_longest_substring(s: str) -> int:
    last = {}; left = ans = 0
    for right, ch in enumerate(s):
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        ans = max(ans, right - left + 1)
    return ans
```

---

Q5. Minimum window substring.
Answer:
```py
from collections import Counter
def min_window(s: str, t: str) -> str:
    need = Counter(t); miss = len(t); i = I = J = 0
    for j, c in enumerate(s, 1):
        miss -= need[c] > 0; need[c] -= 1
        if miss == 0:
            while i < j and need[s[i]] < 0:
                need[s[i]] += 1; i += 1
            if J == 0 or j - i < J - I: I, J = i, j
            need[s[i]] += 1; miss += 1; i += 1
    return s[I:J]
```

---

Q6. Two Sum (hash).
Answer:
```py
def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        if target-x in seen: return [seen[target-x], i]
        seen[x]=i
```

---

Q7. 3Sum (sort + two pointers).
Answer:
```py
def three_sum(a):
    a.sort(); n=len(a); res=[]
    for i in range(n-2):
        if i and a[i]==a[i-1]: continue
        l, r = i+1, n-1
        while l<r:
            s=a[i]+a[l]+a[r]
            if s==0:
                res.append([a[i],a[l],a[r]])
                l+=1; r-=1
                while l<r and a[l]==a[l-1]: l+=1
                while l<r and a[r]==a[r+1]: r-=1
            elif s<0: l+=1
            else: r-=1
    return res
```

---

Q8. Product of array except self (O(n), O(1) extra).
Answer:
```py
def product_except_self(a):
    n=len(a); res=[1]*n; pre=1
    for i in range(n):
        res[i]=pre; pre*=a[i]
    suf=1
    for i in range(n-1,-1,-1):
        res[i]*=suf; suf*=a[i]
    return res
```

---

Q9. Kadane’s algorithm (max subarray).
Answer:
```py
def max_subarray(a):
    best = cur = a[0]
    for x in a[1:]:
        cur = max(x, cur+x); best = max(best, cur)
    return best
```

---

Q10. Longest increasing subsequence (n log n).
Answer:
```py
import bisect
def lis(a):
    tails=[]
    for x in a:
        i=bisect.bisect_left(tails,x)
        if i==len(tails): tails.append(x)
        else: tails[i]=x
    return len(tails)
```

---

## Linked Lists

Q11. Reverse a linked list (iterative).
Answer:
```py
def reverse(head):
    prev=None; cur=head
    while cur:
        cur.next, prev, cur = prev, cur, cur.next
    return prev
```

---

Q12. Detect cycle (Floyd).
Answer:
```py
def has_cycle(head):
    s=f=head
    while f and f.next:
        s=s.next; f=f.next.next
        if s is f: return True
    return False
```

---

Q13. Merge two sorted lists.
Answer:
```py
def merge(l1,l2):
    dummy=tail=ListNode(0)
    while l1 and l2:
        if l1.val<l2.val: tail.next,l1=l1,l1.next
        else: tail.next,l2=l2,l2.next
        tail=tail.next
    tail.next=l1 or l2
    return dummy.next
```

---

Q14. Kth from end (two pointers).
Answer:
```py
def kth_from_end(head,k):
    a=b=head
    for _ in range(k): b=b.next
    while b: a=a.next; b=b.next
    return a
```

---

## Stacks & Queues

Q15. Valid parentheses (stack).
Answer:
```py
def valid(s):
    st=[]; m={')':'(',']':'[','}':'{'}
    for c in s:
        if c in m.values(): st.append(c)
        elif not st or st.pop()!=m[c]: return False
    return not st
```

---

Q16. Min stack (support O(1) min).
Answer:
```py
class MinStack:
    def __init__(self): self.s=[]; self.m=[]
    def push(self,x): self.s.append(x); self.m.append(x if not self.m else min(x,self.m[-1]))
    def pop(self): self.m.pop(); return self.s.pop()
    def top(self): return self.s[-1]
    def getMin(self): return self.m[-1]
```

---

Q17. Monotonic stack for next greater element.
Answer:
```py
def next_greater(a):
    res=[-1]*len(a); st=[]
    for i,x in enumerate(a):
        while st and a[st[-1]]<x: res[st.pop()]=x
        st.append(i)
    return res
```

---

Q18. Sliding window max (deque).
Answer:
```py
from collections import deque
def max_window(a,k):
    dq=deque(); res=[]
    for i,x in enumerate(a):
        while dq and dq[0]<=i-k: dq.popleft()
        while dq and a[dq[-1]]<=x: dq.pop()
        dq.append(i)
        if i>=k-1: res.append(a[dq[0]])
    return res
```

---

## Trees & BST

Q19. Inorder traversal (iterative).
Answer:
```py
def inorder(root):
    st=[]; cur=root; res=[]
    while cur or st:
        while cur: st.append(cur); cur=cur.left
        cur=st.pop(); res.append(cur.val); cur=cur.right
    return res
```

---

Q20. Level-order (BFS).
Answer:
```py
from collections import deque
def level_order(root):
    if not root: return []
    q=deque([root]); res=[]
    while q:
        lvl=[]; 
        for _ in range(len(q)):
            n=q.popleft(); lvl.append(n.val)
            if n.left: q.append(n.left)
            if n.right: q.append(n.right)
        res.append(lvl)
    return res
```

---

Q21. Validate BST.
Answer:
```py
def is_bst(root, lo=float("-inf"), hi=float("inf")):
    if not root: return True
    if not (lo < root.val < hi): return False
    return is_bst(root.left, lo, root.val) and is_bst(root.right, root.val, hi)
```

---

Q22. Lowest common ancestor (BST & general).
Answer:
```py
def lca_bst(root,p,q):
    while root:
        if p.val<root.val>q.val: root=root.left
        elif p.val>root.val<q.val: root=root.right
        else: return root
```
```py
def lca(root,p,q):
    if not root or root in (p,q): return root
    L=lca(root.left,p,q); R=lca(root.right,p,q)
    return root if L and R else L or R
```

---

Q23. Serialize/deserialize binary tree (preorder with sentinel).
Answer:
```py
def serialize(root):
    res=[]
    def dfs(n):
        if not n: res.append('#'); return
        res.append(str(n.val)); dfs(n.left); dfs(n.right)
    dfs(root); return " ".join(res)

def deserialize(s):
    it=iter(s.split())
    def dfs():
        v=next(it)
        if v=='#': return None
        n=TreeNode(int(v)); n.left=dfs(); n.right=dfs(); return n
    return dfs()
```

---

## Heaps & Priority Queues

Q24. Kth largest element.
Answer:
```py
import heapq
def kth_largest(a,k):
    h=a[:k]; heapq.heapify(h)
    for x in a[k:]:
        if x>h[0]: heapq.heapreplace(h,x)
    return h[0]
```

---

Q25. Merge k sorted lists.
Answer:
```py
import heapq
def merge_k(lists):
    h=[]; res=[]; iters=[iter(x) for x in lists]
    for i,it in enumerate(iters):
        try: heapq.heappush(h,(next(it),i))
        except StopIteration: pass
    while h:
        v,i=heapq.heappop(h); res.append(v)
        try: heapq.heappush(h,(next(iters[i]),i))
        except StopIteration: pass
    return res
```

---

## Graphs

Q26. BFS & shortest path (unweighted).
Answer:
```py
from collections import deque, defaultdict
def bfs_shortest(n, edges, s, t):
    g=defaultdict(list)
    for u,v in edges: g[u].append(v); g[v].append(u)
    q=deque([s]); prev={s:None}
    while q:
        u=q.popleft()
        if u==t: break
        for v in g[u]:
            if v not in prev: prev[v]=u; q.append(v)
    if t not in prev: return None
    path=[]; cur=t
    while cur is not None: path.append(cur); cur=prev[cur]
    return path[::-1]
```

---

Q27. DFS with cycle detection (directed).
Answer:
```py
def has_cycle(n, edges):
    g=[[] for _ in range(n)]
    for u,v in edges: g[u].append(v)
    vis=[0]*n  # 0=unseen,1=visiting,2=done
    def dfs(u):
        if vis[u]==1: return True
        if vis[u]==2: return False
        vis[u]=1
        for v in g[u]:
            if dfs(v): return True
        vis[u]=2; return False
    return any(dfs(i) for i in range(n) if vis[i]==0)
```

---

Q28. Topological sort (Kahn).
Answer:
```py
from collections import deque, defaultdict
def topo(n, edges):
    g=defaultdict(list); indeg=[0]*n
    for u,v in edges: g[u].append(v); indeg[v]+=1
    q=deque([i for i in range(n) if indeg[i]==0]); res=[]
    while q:
        u=q.popleft(); res.append(u)
        for v in g[u]:
            indeg[v]-=1
            if indeg[v]==0: q.append(v)
    return res if len(res)==n else None
```

---

Q29. Dijkstra (heap).
Answer:
```py
import heapq, math
def dijkstra(n, edges, s):
    g=[[] for _ in range(n)]
    for u,v,w in edges: g[u].append((v,w)); g[v].append((u,w))
    dist=[math.inf]*n; dist[s]=0
    pq=[(0,s)]
    while pq:
        d,u=heapq.heappop(pq)
        if d!=dist[u]: continue
        for v,w in g[u]:
            nd=d+w
            if nd<dist[v]: dist[v]=nd; heapq.heappush(pq,(nd,v))
    return dist
```

---

Q30. Union-Find (Disjoint Set).
Answer:
```py
class DSU:
    def __init__(self,n): self.p=list(range(n)); self.r=[0]*n
    def find(self,x):
        if self.p[x]!=x: self.p[x]=self.find(self.p[x])
        return self.p[x]
    def union(self,a,b):
        pa,pb=self.find(a),self.find(b)
        if pa==pb: return False
        if self.r[pa]<self.r[pb]: pa,pb=pb,pa
        self.p[pb]=pa
        if self.r[pa]==self.r[pb]: self.r[pa]+=1
        return True
```

---

## Dynamic Programming

Q31. 0/1 Knapsack (n*W).
Answer:
```py
def knap(vals, wts, W):
    dp=[0]*(W+1)
    for v,w in zip(vals,wts):
        for c in range(W, w-1, -1):
            dp[c]=max(dp[c], dp[c-w]+v)
    return dp[W]
```

---

Q32. Coin change (min coins).
Answer:
```py
def coin_change(coins, amount):
    INF=10**9; dp=[0]+[INF]*amount
    for a in range(1, amount+1):
        dp[a]=min((dp[a-c]+1 for c in coins if a>=c), default=INF)
    return dp[amount] if dp[amount]<INF else -1
```

---

Q33. Edit distance.
Answer:
```py
def edit(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n+1): dp[i][0]=i
    for j in range(m+1): dp[0][j]=j
    for i in range(1,n+1):
        for j in range(1,m+1):
            dp[i][j]=min(dp[i-1][j]+1, dp[i][j-1]+1, dp[i-1][j-1]+(a[i-1]!=b[j-1]))
    return dp[n][m]
```

---

Q34. Longest common subsequence.
Answer:
```py
def lcs(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n-1,-1,-1):
        for j in range(m-1,-1,-1):
            dp[i][j]=1+dp[i+1][j+1] if a[i]==b[j] else max(dp[i+1][j], dp[i][j+1])
    return dp[0][0]
```

---

Q35. House robber (linear & circular).
Answer:
```py
def rob(nums):
    def solve(a):
        p=pp=0
        for x in a: p,pp=max(pp+x,p),p
        return p
    return max(nums[0], solve(nums[:-1]), solve(nums[1:])) if len(nums)>1 else nums[0]
```

---

Q36. Palindromic substrings count (expand centers).
Answer:
```py
def count_pal(s):
    n=len(s); ans=0
    for c in range(2*n-1):
        l=c//2; r=l+c%2
        while 0<=l and r<n and s[l]==s[r]:
            ans+=1; l-=1; r+=1
    return ans
```

---

Q37. Burst balloons (interval DP).
Answer:
```py
def burst(nums):
    a=[1]+nums+[1]; n=len(a)
    dp=[[0]*n for _ in range(n)]
    for len_ in range(2,n):
        for i in range(0,n-len_):
            j=i+len_
            dp[i][j]=max(dp[i][k]+a[i]*a[k]*a[j]+dp[k][j] for k in range(i+1,j))
    return dp[0][n-1]
```

---

## Backtracking

Q38. Subsets / combinations.
Answer:
```py
def subsets(a):
    res=[]; cur=[]
    def dfs(i):
        if i==len(a): res.append(cur[:]); return
        cur.append(a[i]); dfs(i+1); cur.pop(); dfs(i+1)
    dfs(0); return res
```

---

Q39. Permutations.
Answer:
```py
def perm(a):
    res=[]; a=list(a)
    def dfs(i):
        if i==len(a): res.append(a[:]); return
        for j in range(i,len(a)):
            a[i],a[j]=a[j],a[i]; dfs(i+1); a[i],a[j]=a[j],a[i]
    dfs(0); return res
```

---

Q40. N-Queens.
Answer:
```py
def nqueens(n):
    cols=set(); d1=set(); d2=set(); res=[]; board=["."*n for _ in range(n)]
    def place(r):
        if r==n: res.append(board[:]); return
        for c in range(n):
            if c in cols or r-c in d1 or r+c in d2: continue
            cols.add(c); d1.add(r-c); d2.add(r+c)
            row=list(board[r]); row[c]='Q'; board[r]="".join(row)
            place(r+1)
            cols.remove(c); d1.remove(r-c); d2.remove(r+c)
            row[c]='.'; board[r]="".join(row)
    place(0); return res
```

---

## Math & Bits

Q41. Sieve of Eratosthenes.
Answer:
```py
def primes(n):
    p=[True]*(n+1); p[0]=p[1]=False
    for i in range(2,int(n**0.5)+1):
        if p[i]: p[i*i:n+1:i]=[False]*len(range(i*i,n+1,i))
    return [i for i in range(2,n+1) if p[i]]
```

---

Q42. Fast power (log n).
Answer:
```py
def powi(x,n):
    res=1
    if n<0: x, n = 1/x, -n
    while n:
        if n&1: res*=x
        x*=x; n//=2
    return res
```

---

Q43. Bit tricks (count set bits).
Answer:
```py
def popcount(x):
    c=0
    while x: x&=x-1; c+=1
    return c
```

---

Q44. Subset enumeration by bitmask.
Answer:
```py
def all_subsets(a):
    n=len(a)
    for m in range(1<<n):
        yield [a[i] for i in range(n) if m>>i & 1]
```

---

Q45. GCD/LCM.
Answer:
```py
import math
lcm = lambda a,b: a//math.gcd(a,b)*b
```

---

## Tries & Strings Advanced

Q46. Trie implementation.
Answer:
```py
class Trie:
    def __init__(self): self.t={}
    def insert(self,w):
        cur=self.t
        for ch in w: cur=cur.setdefault(ch,{})
        cur['$']=True
    def search(self,w):
        cur=self.t
        for ch in w:
            if ch not in cur: return False
            cur=cur[ch]
        return '$' in cur
```

---

Q47. KMP prefix function.
Answer:
```py
def kmp_table(p):
    pi=[0]*len(p); j=0
    for i in range(1,len(p)):
        while j and p[i]!=p[j]: j=pi[j-1]
        if p[i]==p[j]: j+=1; pi[i]=j
    return pi
```

---

Q48. Rabin-Karp rolling hash.
Answer:
```py
def rk(s,p):  # returns first index or -1
    n,m=len(s),len(p)
    if m>n: return -1
    B, M = 256, 10**9+7
    bp=1
    for _ in range(m-1): bp=(bp*B)%M
    hs=hp=0
    for i in range(m):
        hs=(hs*B+ord(s[i]))%M
        hp=(hp*B+ord(p[i]))%M
    for i in range(n-m+1):
        if hs==hp and s[i:i+m]==p: return i
        if i<n-m:
            hs=( (hs-ord(s[i])*bp)*B + ord(s[i+m]) )%M
    return -1
```

---

## Intervals & Greedy

Q49. Merge intervals.
Answer:
```py
def merge_intervals(iv):
    iv.sort(); res=[]
    for s,e in iv:
        if not res or s>res[-1][1]: res.append([s,e])
        else: res[-1][1]=max(res[-1][1],e)
    return res
```

---

Q50. Activity selection (max non-overlap).
Answer:
```py
def max_non_overlap(iv):
    iv.sort(key=lambda x:x[1]); cnt=0; end=-10**18
    for s,e in iv:
        if s>=end: cnt+=1; end=e
    return cnt
```

---

## Matrix & Grid

Q51. Number of islands (DFS/BFS).
Answer:
```py
def islands(g):
    if not g: return 0
    R,C=len(g),len(g[0])
    def dfs(r,c):
        if r<0 or c<0 or r>=R or c>=C or g[r][c]!='1': return
        g[r][c]='0'
        for dr,dc in ((1,0),(-1,0),(0,1),(0,-1)): dfs(r+dr,c+dc)
    cnt=0
    for r in range(R):
        for c in range(C):
            if g[r][c]=='1': cnt+=1; dfs(r,c)
    return cnt
```

---

Q52. Rotting oranges (multi-source BFS).
Answer:
```py
from collections import deque
def oranges(grid):
    R,C=len(grid),len(grid[0]); q=deque(); fresh=0; t=0
    for r in range(R):
        for c in range(C):
            if grid[r][c]==2: q.append((r,c,0))
            if grid[r][c]==1: fresh+=1
    while q:
        r,c,d=q.popleft(); t=max(t,d)
        for dr,dc in ((1,0),(-1,0),(0,1),(0,-1)):
            nr,nc=r+dr,c+dc
            if 0<=nr<R and 0<=nc<C and grid[nr][nc]==1:
                grid[nr][nc]=2; fresh-=1; q.append((nr,nc,d+1))
    return t if fresh==0 else -1
```

---

Q53. Shortest path in binary matrix (8 dirs).
Answer:
```py
from collections import deque
def shortest_path_bin(g):
    n=len(g)
    if g[0][0] or g[n-1][n-1]: return -1
    q=deque([(0,0,1)]); seen={(0,0)}
    for r,c,d in q:
        if r==n-1 and c==n-1: return d
        for dr in (-1,0,1):
            for dc in (-1,0,1):
                if dr==dc==0: continue
                nr,nc=r+dr,c+dc
                if 0<=nr<n and 0<=nc<n and not g[nr][nc] and (nr,nc) not in seen:
                    seen.add((nr,nc)); q.append((nr,nc,d+1))
    return -1
```

---

## Advanced Topics

Q54. Meeting rooms II (min rooms via heap).
Answer:
```py
import heapq
def min_rooms(iv):
    iv.sort(key=lambda x:x[0]); h=[]
    for s,e in iv:
        if h and h[0]<=s: heapq.heapreplace(h,e)
        else: heapq.heappush(h,e)
    return len(h)
```

---

Q55. Median of two sorted arrays (log).
Answer:
```py
def kth(a,b,k):
    i=j=0
    while True:
        if i==len(a): return b[j+k-1]
        if j==len(b): return a[i+k-1]
        if k==1: return min(a[i],b[j])
        ii=min(i+k//2-1,len(a)-1); jj=min(j+k//2-1,len(b)-1)
        if a[ii]<=b[jj]: k-=ii-i+1; i=ii+1
        else: k-=jj-j+1; j=jj+1

def median(a,b):
    n=len(a)+len(b)
    if n%2: return kth(a,b,n//2+1)
    return (kth(a,b,n//2)+kth(a,b,n//2+1))/2
```

---

Q56. Serialize/deserialize N‑ary tree.
Answer:
- Use child counts or delimiters; level-order with `None` separators for simplicity.

---

Q57. Trie with word search (board DFS + pruning).
Answer:
- Combine trie + backtracking; cut branches early when no prefix.

---

Q58. Minimum spanning tree (Kruskal).
Answer:
```py
def mst_kruskal(n, edges):
    d=DSU(n); cost=0; cnt=0
    for w,u,v in sorted(edges):
        if d.union(u,v): cost+=w; cnt+=1
    return cost if cnt==n-1 else None
```

---

Q59. Bellman-Ford (neg edges).
Answer:
```py
def bellman_ford(n, edges, s):
    dist=[float('inf')]*n; dist[s]=0
    for _ in range(n-1):
        changed=False
        for u,v,w in edges:
            if dist[u]+w<dist[v]: dist[v]=dist[u]+w; changed=True
        if not changed: break
    neg_cycle=any(dist[u]+w<dist[v] for u,v,w in edges)
    return dist, neg_cycle
```

---

Q60. Max submatrix sum (2D Kadane).
Answer:
```py
def max2d(mat):
    R,C=len(mat),len(mat[0]); best=-10**18
    for top in range(R):
        acc=[0]*C
        for bot in range(top,R):
            for c in range(C): acc[c]+=mat[bot][c]
            cur=acc[0]; best=max(best,cur)
            for x in acc[1:]:
                cur=max(x,cur+x); best=max(best,cur)
    return best
```

---

## Templates (copy & adapt)

Q61. Binary search template.
Answer:
```py
def bsearch(lo, hi, ok):
    while lo < hi:
        mid = (lo + hi) // 2
        if ok(mid): hi = mid
        else: lo = mid + 1
    return lo
```

---

Q62. BFS template.
Answer:
```py
from collections import deque
def bfs(start, adj):
    q=deque([start]); seen={start}
    while q:
        u=q.popleft()
        for v in adj(u):
            if v not in seen:
                seen.add(v); q.append(v)
```

---

Q63. DFS recursive/iterative.
Answer:
```py
def dfs(u, adj, seen):
    seen.add(u)
    for v in adj(u):
        if v not in seen: dfs(v, adj, seen)
```
```py
def dfs_iter(start, adj):
    st=[start]; seen=set()
    while st:
        u=st.pop()
        if u in seen: continue
        seen.add(u); st.extend(adj(u))
```

---

Q64. Backtracking template.
Answer:
```py
def backtrack(path, choices):
    if done(path): ans.append(path[:]); return
    for c in choices(path):
        apply(path,c); backtrack(path,choices); undo(path,c)
```

---

Q65. Prefix sums (1D & 2D).
Answer:
```py
def prefix(a):
    pre=[0]
    for x in a: pre.append(pre[-1]+x)
    return pre
```
```py
def prefix2d(mat):
    R,C=len(mat),len(mat[0]); pre=[[0]*(C+1) for _ in range(R+1)]
    for r in range(1,R+1):
        row=0
        for c in range(1,C+1):
            row += mat[r-1][c-1]
            pre[r][c]=pre[r-1][c]+row
    return pre
```

---

Q66. Monotonic queue for window min/max.
Answer:
```py
from collections import deque
class MonoQ:
    def __init__(self, cmp): self.dq=deque(); self.cmp=cmp
    def push(self, i, val):
        while self.dq and self.cmp(self.dq[-1][1], val): self.dq.pop()
        self.dq.append((i,val))
    def pop(self, i, k):
        if self.dq and self.dq[0][0]<=i-k: self.dq.popleft()
    def best(self): return self.dq[0][1]
```

---

## Complexity & Proof

Q67. Why Dijkstra fails with negative edges?
Answer:
- Greedy property breaks; a later relaxation could improve already visited nodes.

---

Q68. Correctness intuition for union-find with path compression + union by rank.
Answer:
- Achieves near O(α(n)) amortized; almost constant by keeping trees shallow.

---

Q69. Exchange argument in greedy scheduling.
Answer:
- Sorting by earliest finish time is optimal; any optimal solution can be locally improved by swapping.

---

Q70. DP vs Greedy boundary.
Answer:
- If optimal substructure + greedy-choice property holds, greedy works; else DP is required.

---

## Practice Checklist (Q71–Q120)
Answer:
- Implement: Trie+DFS word search, KMP, Aho–Corasick idea, Median maintenance (two heaps), LRU cache (OrderedDict), LFU cache (freq map + DLL), Sudoku solver (backtrack + bitmasks), Restore IP addresses, Serialize N‑ary tree, Alien dictionary (topo), Course schedule variants, Shortest path DAG, Strongly connected components (Kosaraju/Tarjan), Max rectangle in histogram/matrix (monotonic stack), Union area of rectangles (sweep line), Range sum query (Fenwick/Segment tree), Subset sum / partition equal subset, Interleaving strings DP, Word break + min cuts (DP), Decode ways, Coin change variants, Envelope nesting (LIS 2D), Skyline problem (heap + events), Minimum window subsequence, Predict the winner (game DP), Edit distance with ops reconstruction, and Classic backtracking puzzles.
