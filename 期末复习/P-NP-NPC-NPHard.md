# P-NP-NPC

### 1 P问题

#### 1.1 多项式时间算法

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250101224329483.png" alt="image-20250101224329483" style="zoom:28%;" />

- 0-1背包的动态规划算法、暴力判定素数算法不属于多项式时间算法。

#### 1.2 P问题

​	具有多项式时间算法的判定问题。（要求问题本身属于判定问题）

- ##### 实例

  - 2-SAT
  - 素数判定问题
  - 部分背包判定问题（0-1背包判定问题目前未找到多项式时间算法，所以无法判断）
  - 二分图最大匹配的判定问题
  - 单源最短路的判定问题
  - 连通无向图是否为树的判定问题（DFS可在多项式时间内求解）

- ##### P类问题

  - 所有P问题的集合。
  - 如何判断问题属于（或不属于）P类？
    - 判断属于：找到多项式时间算法
    -  判断不属于：证明不存在任何多项式时间算法



### 2 NP问题

#### 2.1 多项式时间可验证

​	**证书**指对应于判定结果为“是”的一组对象。

​	给定问题实例编码x和称为“证书”的二进制编码y，如果存在一个证书y满足A(x,y) = 1，则称算法A验证了输入x。

​	多项式时间可验证即在多项式时间内，使用算法A验证了输入x。

​	例如 0-1背包判定问题



#### 2.2 NP问题

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102002132061.png" alt="image-20250102002132061" style="zoom:30%;" />

- 即算法A在多项式时间内验证了判定问题Q
- NP问题是否存在多项式时间算法仍然是开放性问题。
- **实例**
  - 合数判定问题
  - 顶点覆盖判定问题
  - 生成树判定问题
  - 0-1背包判定问题
  - 子集和判定问题
  - 布尔公式的可满足性问题（SAT）
  - 3-CNF的可满足性问题（3-SAT）



### 3 NPC问题

#### 3.1 规约

​	常用来描述两个问题间的关系。

​	如果问题𝑸1的每个实例都可以“重新表述”为𝑸2问题的一个实例，则称𝑸1可归约为𝑸2，记作𝑸1 ≤ 𝑸2。

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102003710765.png" alt="image-20250102003710765" style="zoom:30%;" />

#### 3.2 多项式时间规约

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102003903280.png" alt="image-20250102003903280" style="zoom:30%;" />



#### 3.3 NPC(NP-Complete) NP完全问题

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102004007397.png" alt="image-20250102004007397" style="zoom:33%;" />

理解：Q更难

- NPC ⊆ NP

- NPC包含了NP中所有最难的问题，是一类被认为难解问题的集合

- 要么所有NPC均多项式时间可解，要么所有NPC均多项式时间不可解。

- ##### 如何判定Q ∈ NPC

  - 证明𝑸 ∈ NP
  - 找到NPC问题𝑸𝟎，使得𝑸𝟎 ≤𝒑 𝑸

- ##### 实例

  <img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102010153243.png" alt="image-20250102010153243" style="zoom:20%;" />

  - 3-CNF可满足性问题（3-SAT）

  - 团问题（DClique）

    <img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102010323759.png" alt="image-20250102010323759" style="zoom:20%;" />

  - 顶点覆盖问题（DVC）

  - 独立集问题（DIS）

    <img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102010257403.png" alt="image-20250102010257403" style="zoom:23%;" />

  - 旅行商（TSP判定）



#### 3.4 第一个NPC问题：布尔可满足性问题（SAT）

​	如果存在一种布尔变量分配方案，使得布尔表达式的最终结果为1，则称该**布尔表达式可满足**。

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102005324080.png" alt="image-20250102005324080" style="zoom:20%;" />



- ##### **SAT**

  - 判定给定的布尔表达式是否“可满足”
  - SAT ∈ NP

- ##### **k-SAT**

  - k-CNF（k合取范式）

    <img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102005835637.png" alt="image-20250102005835637" style="zoom:30%;" />

    例如 3-CNF：<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102005941570.png" alt="image-20250102005941570" style="zoom:33%;" />

  - **定义**

    判定给定的k-CNF范式是否“可满足”。

  - 2-SAT ∈ P

  - 3-SAT ∈ NP



#### 3.4 定理

​	如果存在多项式时间可解的NPC问题，则所有NP问题均为多项式时间可解。

- 换言之，P = NP
-  截止目前，仍未找到多项式时间可解的NPC问题



### 4 NP难问题

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102004514632.png" alt="image-20250102004514632" style="zoom:33%;" />



### 5 P、NP、NPC、NP-Hard

​	P是否等于NP仍然无法判断。

#### 5.1 情况一 P ≠ NP

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102004729964.png" alt="image-20250102004729964" style="zoom:30%;" />

#### 5.2 情况二 P = NP 则 P = NP = NPC

<img src="/Users/chenjingyi/Library/Application Support/typora-user-images/image-20250102004805627.png" alt="image-20250102004805627" style="zoom:30%;" />

​	



### 6 题目

> 任何NPC问题和任何NP-Hard问题都是NP问题。

错误。任何NPC问题都是NP问题，但是不是所有的NP-Hard问题都是NP问题，因为它们可能不满足“在多项式时间内可以验证一个解”的条件。



> 如果一个问题是 NP-Hard 问题，那么它一定是 NP 问题。

错误。NP-hard 类问题不一定属于 NP 类，因为它们可能不满足“在多项式时间内可以验证一个解”的条件。所有 NPC问题都是 NP-hard 问题，但并非所有 NP-hard 问题都是 NP 问题。



> P问题∩NPC问题=∅。

无法判定。**现在关于 P 问题和 NP 问题是否相等还没有定**论。NPC 问题是指所有 NP 问题都可以规约到的问题的集合。若 P = N P ，则交集确为空集。若 P ̸= N P ，则不为空集。



>若 TSP 问题无法在多项式时间内被解决，则 3-SAT 问题也无法在多项式时间内被解决。

正确。（TSP ∈ NPC）



> 对某问题 X ∈ NP 而言，若可以证明规约式 3-SAT ≤p X，则 X ∈ NPC。

正确。(NPC问题的判定)



>对于任意一个包含𝑛个点的图𝐺(𝑉, 𝐸)，如果能在𝑂(𝑛^9)时间求出其最大独立集，那么所有的𝑁P𝐶问题都可以在多项式时间复杂度内被解决。

正确。独立集问题属于NPC问题。如果存在多项式时间可解的NPC问题，则所有NP问题均为多项式时间可解。



> 给定一个包含𝑛个点的图𝐺，判断图𝐺中是否包含大小为 5 的团无法在多项式时间内被解决。

错误。可以通过枚举在$O(10^5)$的复杂度解决。



>对某问题𝑋 ∈ 𝑁P而言，若可以证明归约式𝑋 ≤𝑝 3-𝑆*AT*，则 𝑋无法在多项式时间内被解决。

错误。这个式子只能说明 3-SAT比 X 难，并不能说明 X 不能在多项式时间内解决。



>若TSP问题无法在多项式时间内被解决，则3-SAT问题也无法在多项式时间内被解决。

正确。

