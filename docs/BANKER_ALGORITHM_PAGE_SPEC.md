# 银行家算法页面程序说明文档

> 本文档对应 `index.html` 中内联 JavaScript 实现的银行家算法演示程序。

---

## 1 页面数据结构

### 1.1 资源对象构造函数

页面通过四个构造函数创建资源向量，每个实例均包含 `A`、`B`、`C` 三个数值属性，分别对应三类资源的数量。

| 构造函数 | 含义 | 教科书对应 |
|---|---|---|
| `Available(A, B, C)` | 系统当前可用资源向量 | Available 向量 |
| `Max(A, B, C)` | 进程最大资源需求 | Max 矩阵的一行 |
| `Need(A, B, C)` | 进程仍需资源量 | Need 矩阵的一行 |
| `Allocation(A, B, C)` | 进程已分配资源量 | Allocation 矩阵的一行 |

### 1.2 全局可用资源 `Av`

```js
var Av = new Available(3, 3, 2);
```

表示 **t0 时刻** 系统可用资源向量 `Available = (3, 3, 2)`。注释中提到系统初始总资源为 `(10, 5, 7)`，与教科书经典例题一致。

### 1.3 进程数组 `P`

每个进程 `Pi` 被组织为一个长度为 3 的数组：

```
P[i] = [ Max_i, Need_i, Allocation_i ]
//        [0]     [1]        [2]
```

> **注意：** 数组下标顺序为 `[Max, Need, Allocation]`，与部分教科书按 `[Max, Allocation, Need]` 排列的习惯不同。后续代码中 `P[num][1]` 指向 Need，`P[num][2]` 指向 Allocation。

五个进程组成总进程表：

```js
var P = [P0, P1, P2, P3, P4];
```

初始值汇总（与页面表格 HTML 对应）：

| 进程 | Max (A B C) | Allocation (A B C) | Need (A B C) |
|------|------------|-------------------|-------------|
| P0 | 7 5 3 | 0 1 0 | 7 4 3 |
| P1 | 3 2 2 | 2 0 0 | 1 2 2 |
| P2 | 9 0 2 | 3 0 2 | 6 0 0 |
| P3 | 2 2 2 | 2 1 1 | 0 1 1 |
| P4 | 4 3 3 | 0 0 2 | 4 3 1 |

---

## 2 页面表格字段与教科书的对应关系

页面 `<table>` 各列与教科书银行家算法数据结构的映射如下：

| 表格列名 | 教科书概念 | 说明 |
|---|---|---|
| 进程号P | 进程标识 Pi | 进程编号 0-4 |
| Max | Max 矩阵 | 进程对各资源的最大需求量 |
| Allocation | Allocation 矩阵 | 当前已分配给进程的资源量 |
| Need | Need 矩阵 | 进程还需要的资源量，Need = Max - Allocation |
| Available | Available 向量 | 系统当前可用资源（仅 P0 行填写） |
| Work+Allocation | Work + Allocation | 安全性检查中，进程完成后释放的资源总量 |

---

## 3 「提交资源」按钮逻辑

绑定于 `.putval` 按钮的点击事件，模拟进程提出 **资源请求 Request**。

### 3.1 执行流程

```
输入: pnum (进程号), A, B, C (请求资源量)

1. 解析输入
   num  <- parseInt(pnum)
   numA <- parseInt(A)
   numB <- parseInt(B)
   numC <- parseInt(C)

2. 合法性检查 ── 请求量 <= 需求量
   IF numA > P[num][1].A OR numB > P[num][1].B OR numC > P[num][1].C THEN
       alert("申请的资源已经大于Need！")
       RETURN
   END IF

3. 可行性检查 ── 请求量 <= 可用量
   IF numA > Av.A OR numB > Av.B OR numC > Av.C THEN
       alert("请等待")
       RETURN
   END IF

4. 试探性分配
   4a. 覆写 Need 为请求量
       P[num][1].A <- numA
       P[num][1].B <- numB
       P[num][1].C <- numC

   4b. 扣减 Available
       Av.A <- Av.A - P[num][1].A
       Av.B <- Av.B - P[num][1].B
       Av.C <- Av.C - P[num][1].C    // ← 原代码此行存在笔误，见第 5 节

   4c. 增加 Allocation
       P[num][2].A <- P[num][2].A + numA
       P[num][2].B <- P[num][2].B + numB
       P[num][2].C <- P[num][2].C + numC

   4d. 减少 Need
       P[num][1].A <- P[num][1].A - numA
       P[num][1].B <- P[num][1].B - numB
       P[num][1].C <- P[num][1].C - numC
```

### 3.2 与教科书「资源请求算法」的对照

教科书标准步骤：

1. **Request_i <= Need_i** —— 对应上述步骤 2
2. **Request_i <= Available** —— 对应上述步骤 3
3. **试探分配**：Available -= Request; Allocation += Request; Need -= Request —— 对应上述步骤 4
4. **调用安全性算法**，若不安全则回滚 —— 本页面 **未自动调用**，需用户手动点击「判断安全序列」按钮

---

## 4 「判断是否存在安全序列」按钮逻辑

绑定于 `.safebtn` 按钮的点击事件，执行安全性算法。

### 4.1 执行流程

```
1. 连续调用 safe() 函数 5 次（对应 5 个进程）

2. 统计 <ul> 中 <b> 子元素数量（即已完成进程数）
   IF count(<b>) < 5 THEN
       显示 "系统处于不安全状态"（红色背景）
   ELSE
       显示 "系统安全"（绿色背景）
   END IF
```

### 4.2 `safe()` 函数 ── 安全性检查核心

```
FUNCTION safe():
    FOR i = 0 TO P.length - 1:
        // 跳过已标记完成的进程（被替换为 "hello" 字符串）
        IF P[i][1].A <= Av.A AND P[i][1].B <= Av.B AND P[i][1].C <= Av.C THEN
            // 模拟进程完成，释放资源
            Av.A <- Av.A + P[i][2].A    // Work = Work + Allocation_i
            Av.B <- Av.B + P[i][2].B
            Av.C <- Av.C + P[i][2].C

            P.splice(i, 1, "hello")     // 标记进程已完成

            向 <ul> 追加 <b>Pi</b>       // 记录安全序列中的进程
        END IF
    END FOR
END FUNCTION
```

### 4.3 与教科书「安全性算法」的对照

教科书标准伪代码：

```
Work <- Available
Finish[0..n-1] <- false

REPEAT
    找到满足 Finish[i] == false AND Need_i <= Work 的进程 i
    IF 找到 THEN
        Work <- Work + Allocation_i
        Finish[i] <- true
    ELSE
        BREAK
    END IF
UNTIL 所有进程均检查完毕

IF 所有 Finish[i] == true THEN 安全 ELSE 不安全
```

页面代码用 **外部固定 5 次调用 `safe()`** 代替了教科书的 `REPEAT...UNTIL` 循环；用 **`splice` 替换为字符串** 代替了 `Finish[]` 布尔数组；用 **直接修改 `Av`** 代替了 `Work` 工作向量。

---

## 5 与标准算法的差异说明

以下逐项列出本页面实现与教科书标准银行家算法的差异，适合答辩时参考。

### 5.1 无 `Work` 工作向量，直接修改 `Available`

| 标准算法 | 本页面实现 |
|---|---|
| 声明 `Work` 副本 `Work <- Available`，安全性检查在 `Work` 上操作，不改变 `Available` | 安全性检查直接修改全局变量 `Av` |

**影响：** 安全性检查执行后 `Av` 的值已被改变，无法在不刷新页面的情况下重复进行安全性检查或回滚试探分配。

### 5.2 无 `Finish[]` 布尔数组

| 标准算法 | 本页面实现 |
|---|---|
| 使用 `Finish[i]` 标记进程 i 是否可完成 | 使用 `P.splice(i, 1, "hello")` 将已完成进程替换为字符串 `"hello"` |

**原理：** 被替换为字符串后，`"hello"[1]` 为字符 `'e'`，`'e'.A` 为 `undefined`，`undefined <= Av.A` 为 `false`，因此后续遍历会自动跳过该位置。

### 5.3 固定调用 5 次 `safe()` 代替循环

| 标准算法 | 本页面实现 |
|---|---|
| 使用 `REPEAT...UNTIL` 或 `while` 循环，直到找不到可完成的进程 | 在按钮事件中连续调用 `safe()` 5 次 |

**影响：** 该设计隐含假设进程总数固定为 5。若进程数增加，需同步增加 `safe()` 的调用次数。每次 `safe()` 调用相当于标准算法外层循环的一轮遍历。

### 5.4 进程数组内部元素顺序不同

| 标准算法常见排列 | 本页面实现 |
|---|---|
| `[Max, Allocation, Need]` | `[Max, Need, Allocation]` —— `P[i][1]` 是 Need，`P[i][2]` 是 Allocation |

功能上无差异，但阅读代码时需注意下标含义。

### 5.5 「提交资源」中的试探分配逻辑缺陷

标准算法在试探分配后应 **自动调用安全性算法**，若系统不安全则 **回滚分配**。本页面实现中：

- 试探分配与安全性检查分离为两个独立按钮，不会自动回滚。
- 步骤 4a 先将 Need 覆写为请求值 `Request`，再在步骤 4d 中从中减去 `Request`，导致分配后 Need 归零，与标准公式 `Need_new = Need_old - Request` 结果不符。
- 第 204 行 `Av.B = Av.A - P[num][1].B` 存在笔误，应为 `Av.C = Av.C - P[num][1].C`，导致 Available 的 C 分量未被正确扣减、B 分量被错误计算。

### 5.6 安全序列结果仅通过 DOM 判定

| 标准算法 | 本页面实现 |
|---|---|
| 检查 `Finish[]` 数组是否全部为 `true` | 统计 `<ul>` 下 `<b>` 元素的个数是否等于 5 |

判定逻辑依赖 DOM 元素计数而非程序内部状态。

### 5.7 差异总结表

| 对比项 | 教科书标准 | 本页面实现 |
|---|---|---|
| 工作向量 | `Work`（Available 的副本） | 直接修改 `Av` |
| 完成标记 | `Finish[i]` 布尔数组 | `splice` 替换为 `"hello"` |
| 外层循环 | `while` / `repeat-until` | 固定调用 5 次 `safe()` |
| 安全性检查触发 | 试探分配后自动调用 | 手动按钮触发 |
| 不安全时回滚 | 自动回滚试探分配 | 不支持回滚 |
| 结果判定 | 检查 `Finish[]` | 计数 DOM `<b>` 元素 |

---

## 附：页面操作流程

1. 在输入框中填写 **进程号**（0-4）及 **请求资源量** A、B、C
2. 点击「提交」按钮，执行资源请求的合法性检查与试探分配
3. 点击「判断是否存在安全序列」按钮，运行安全性算法
4. 页面底部显示安全序列（如 `P1 P3 P4 P0 P2`）及系统安全状态
