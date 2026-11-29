# Day 9：把训练好的模型接进 C++（`model.h` / `model.cpp`）

这份文档解释：**C++ 怎么加载模型、怎么算 136 维特征、怎么保证和 Python 一致**。
对应代码：`model.h`（18 行）、`model.cpp`（186 行）。

---

## 1. 为什么需要模型

Day 8 的规则打分器只能识别"显式标记"：

```
The book | that you lent me ...
          ↑ that 在词表里，能断
```

但很多边界没有标记：

```
A sentence can hold a memory | we did not know we had.
                             ↑ 定语从句，没有任何引导词
```

规则在这里只能靠"到 9 个词了必须断"，结果切在 `did | know` 中间。

模型的作用：**从大量标注数据里学到"这种结构该在哪里断"**，弥补规则的盲区。

---

## 2. 模型文件长什么样

`models/gap_model.txt`：

```
chunkreader-gap-model v1
dim 136
bias -1.234567
0 0.012345
7 -0.045600
58 0.331200
...
```

| 行 | 含义 |
|---|---|
| 第 1 行 | 格式标识，用来校验文件没拿错 |
| `dim 136` | 特征维度，必须是 136 |
| `bias X` | 偏置 |
| `i w` | 第 i 维的权重 w，**没出现的维度权重为 0**（稀疏存储） |

只有 1.7 KB——因为大部分权重接近 0，被省略了。

---

## 3. 打分的本质

```
logit = bias + Σ (w[i] × v[i])
```

`v` 是 136 维特征向量，`w` 是权重。**打分就是一个点积**。

`logit` 是"未过 sigmoid 的分数"：

- `logit = 0` → 概率 0.5
- `logit = 2.2` → 概率 0.9
- `logit = -2.2` → 概率 0.1

模型本身只输出这个数，**要不要断由 DP 决定**。

---

## 4. 136 维特征怎么算

| 下标 | 维度 | 内容 |
|---|---|---|
| 0–7 | 8 | 数值特征 |
| 8–58 | 51 | 左词功能词 one-hot（0 = 不在表里，1..50 = 表内序号） |
| 59–109 | 51 | 右词功能词 one-hot |
| 110–116 | 7 | 左侧最近标点的类别 |
| 117–123 | 7 | 右侧最近标点的类别 |
| 124–129 | 6 | 左词词形 |
| 130–135 | 6 | 右词词形 |

### 4.1 数值特征（0–7）

先定义三个量：

| 量 | 含义 |
|---|---|
| `rank` | 当前空隙在"所有词间空隙"里的序号（从 0 开始） |
| `total` | 该句词间空隙总数 |
| `since` | 从左边最近的标点到现在，经过多少个词 |
| `until` | 从右边开始到下一个标点，还有多少个词 |

```
v[0] = rank / (total - 1)         句子中的相对位置
v[1] = min(since, 12) / 12        已经读了多长
v[2] = min(until, 30) / 30        离下一个标点还有多远
v[3] = min(n, 40) / 40            句子长度
v[4] = min(左词字符数, 15) / 15
v[5] = min(右词字符数, 15) / 15
v[6] = 1 if 这是最后一个空隙 else 0
v[7] = 1 if since >= 8 else 0     快超长了
```

### 4.2 功能词 one-hot

读 `data/function_words.txt`，第 k 行对应下标 `8 + k`（左词）或 `59 + k`（右词）。

```
第 1 行 that   → 左词是 that 时 v[9] = 1，右词是 that 时 v[60] = 1
不在表里        → v[8] = 1（右词对应 v[59] = 1）
```

**表里的顺序就是下标**，不能重排。

### 4.3 标点类别（110–116、117–123）

| 值 | 类别 |
|---|---|
| 0 | 附近没有标点 |
| 1 | `,` |
| 2 | `.` `!` `?` `…` |
| 3 | `;` `:` |
| 4 | `-` `—` `–` |
| 5 | 引号、括号 |
| 6 | 其它 |

### 4.4 词形（124–129、130–135）

按优先级判断，命中即停：

| 值 | 条件 |
|---|---|
| 3 | 含数字 |
| 4 | 长度 ≤ 2 |
| 2 | 全大写 |
| 1 | 首字母大写、其余小写 |
| 0 | 全小写 |
| 5 | 其它 |

---

## 5. 代码结构（`model.cpp`）

| 函数 | 作用 |
|---|---|
| `charCount` | 数 UTF-8 **字符**数（不是字节） |
| `lowerAscii` | 转小写（只处理 ASCII） |
| `punctClass` | 标点 → 0..6 |
| `shapeOf` | 词 → 0..5 |
| `loadWeights` | 解析模型文件 |
| `loadFunctionWords` | 解析词表，顺便去掉可能的 BOM |
| `score` | 构造 136 维向量并点积 |

---

## 6. 怎么保证和 Python 一致

这是整个模块最关键的部分。**两边必须用同一套特征定义**，否则模型输出没有意义。

### 验证方法

C++ 提供 `--logits` 模式：

```powershell
.\x64\Debug\ChunkReader.exe --logits data\sample.txt
```

输出每个空隙的分数：

```
0,-2.2510;1,-0.2600;2,2.2440;...
```

然后用 Python 在同一批句子上重算，逐个比较：

```python
import features, export_model, numpy as np
w, b = export_model.read_model("models/gap_model.txt")
fw = features.load_function_words("data/function_words.txt")

for gap, vec in features.sentence_features(tokens, fw):
    logit = float(np.dot(vec, w)) + b
```

**实测结果**：36 个空隙，最大差异 `0.000000`——逐位一致。

### 一旦不一致，先查这三处

| 症状 | 原因 |
|---|---|
| 差一个固定常数 | `bias` 解析错了 |
| 个别空隙差很多 | 功能词表顺序/内容不一致 |
| 中文句子上差 | 字符数 vs 字节数（C++ 用了 `text.size()`） |

第三条特别隐蔽：Python 的 `len("café")` 是 4，C++ 的 `size()` 是 5。
所以 `charCount` 要跳过 UTF-8 续字节：

```cpp
for (unsigned char c : s) {
    if ((c & 0xC0) != 0x80) ++n;   // 续字节是 10xxxxxx
}
```

---

## 7. `breakCost = 1.73` 是怎么来的

模型输出的是 `logit`，DP 需要一个"断一次的代价"。
Python 训练时用阈值 0.85 决定断不断，换算成 logit 就是：

```
τ = log(0.85 / (1 - 0.85)) = log(5.667) ≈ 1.734
```

所以 C++ 里：

```cpp
if (model.ready()) {
    opt.model = &model;
    opt.breakCost = 1.73;
}
```

**含义**：只有当 `logit > 1.73`（概率 > 0.85）时，断才划算。
这与 Python 的 `decode.py` 完全等价。

---

## 8. 加载失败会怎样

```cpp
if (!model.loadWeights("models/gap_model.txt", err)) {
    cerr << "[提示] " << err << "，改用规则打分\n";
}
```

三种情况都会自动退回规则：

| 情况 | 处理 |
|---|---|
| 模型文件不存在 | 用规则 |
| 维度不是 136 | 用规则 |
| 词表不是 50 个 | 用规则 |

**程序不会崩**，这是答辩时可以强调的健壮性设计。

---

## 9. 效果对比

```powershell
.\x64\Debug\ChunkReader.exe --rules --json data\sample.txt   # 规则
.\x64\Debug\ChunkReader.exe --json data\sample.txt           # 模型
```

第二句的差别：

```
规则：A sentence can hold a memory we did not | know we had.    [9, 3]
模型：A sentence can hold a memory | we did not know we had.    [6, 6]
```

模型断在定语从句起点，规则是被长度逼着断的。

---

## 10. 局限（写进报告）

- 模型只用**表层特征**，没有词性/句法，非标记边界仍然弱（测试集 F1 0.47）
- 训练数据是 UD 树库推导的银标签，不是人工朗读标注
- 对中文、数字、缩写没有专门处理

这些不是"没做完"，而是**已知边界**——报告里写清楚，反而是加分项。
