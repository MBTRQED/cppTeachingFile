# Day 8：打分与动态规划（`chunk.h` / `chunk.cpp`）

这份文档解释：**怎么把一串 token 变成若干语块**。
对应代码：`chunk.h`（22 行）、`chunk.cpp`（152 行）。

---

## 1. 问题定义

输入：一个句子的 token 序列（词 + 标点）。

```
The book that you lent me was fascinating .
 0   1     2    3   4    5   6      7      8
```

输出：若干个语块，每个是 token 的一段区间。

```
[0,2) The book      [2,8) that you lent me was fascinating    [8,9) .
```

**要做的事**：在每个"词与词之间的空隙"上决定断还是不断。

空隙用下标表示：`gap = i` 表示 `toks[i]` 与 `toks[i+1]` 之间。
上面这句话有 8 个 token 间空隙，只有 7 个是"词间空隙"（最后一个在 `fascinating` 和 `.` 之间，标点前的空隙不参与）。

---

## 2. 为什么不能贪心

最直觉的做法：从左到右，攒够 9 个词就断。

```
A sentence can hold a memory we did not | know we had.
                            ↑ 第 9 个词，硬断
```

结果把 `did not know` 拆开了。但更好的切法是在 `memory` 后断——那里是定语从句的起点。

**贪心只看"当前块多长"，看不到后面的结构**。动态规划（DP）能全局权衡。

---

## 3. 打分函数：`scoreGap`

`scoreGap(toks, gap)` 返回一个分数，越大越该断。

| 规则 | 分数 | 理由 |
|---|---|---|
| 右词是**从句引导词**（that/which/because…） | **+4.0** | 从句起点，朗读时必然停顿 |
| 右词是**粘着词**（the/a/of/to/and…） | **−2.5** | "a way \| to escape" 是错的 |
| 左词是**限定词**（the/a/this…） | **−2.0** | "the \| book" 是错的 |
| 左词是**介词**（of/in/at…） | **−2.0** | "of \| the" 是错的 |
| 左词很长（≥ 8 字符） | +0.3 | 长词后换气更自然 |
| 距上一个标点 ≥ 6 词 | +0.3 × (超出词数) | 防止一口气读二十个词 |

代码里对应：

```cpp
if (contains(kCues, ..., rw)) s += 4.0;
if (contains(kStickyRight, ..., rw)) s -= 2.5;
if (contains(kDeterminers, ..., lw)) s -= 2.0;
if (contains(kPreps, ..., lw)) s -= 2.0;
if (left.text.size() >= 8) s += 0.3;
if (since >= 6) s += 0.3 * (since - 6);
```

> `lw` / `rw` 是左右词的**小写形式**，避免 `That` 匹配不上 `that`。

---

## 4. 为什么还要"断一次的代价"

如果只按分数断，只要分数是正的就会断——句子会被切碎。

所以 DP 里每断一次要付出 `breakCost`：

```cpp
const double kBreakCost = 1.5;   // 规则模式
gain = scoreGap(toks, gap) - opt.breakCost;
```

**只有当"断这里的好处 > 1.5"时才值得断**。
引导词 +4.0 减去 1.5 还剩 +2.5，划算；普通位置 0 − 1.5 = −1.5，不划算。

---

## 5. DP 的状态与转移

对一段连续的词（长度 m），定义：

```
best[j] = 前 j 个词的最优总分（j 从 0 到 m）
prev[j] = 让 best[j] 最大的那个"上一刀"的位置
```

转移：

```
best[0] = 0
best[j] = max over k ∈ [j - maxWords, j - minWords] of:
              best[k] + gain(在第 k 个词前断开)
```

- `j - k` 就是这一块的长度，必须落在 `[minWords, maxWords]`
- 如果 `k == 0`，说明这是第一块，前面没有空隙，不计 gain
- 如果 `j == m`，说明到了段尾，**不计 gain**（段尾本来就该停）

代码：

```cpp
for (int j = 1; j <= m; ++j) {
    const int lo = max(0, j - opt.maxWords);
    const int hi = j - opt.minWords;
    for (int k = lo; k <= hi; ++k) {
        if (best[k] <= -1e17) continue;
        double gain = 0.0;
        if (k > 0) {
            const size_t gap = start + k - 1;   // 换算成全句下标
            gain = base - opt.breakCost;
        }
        const double cand = best[k] + gain;
        if (cand > best[j]) { best[j] = cand; prev[j] = k; }
    }
}
```

> `-1e17` 表示"不可达"。比如 `j=1` 时 `hi = 1 - minWords = -1`，循环不执行，`best[1]` 保持不可达——因为一块至少要 2 个词。

## 6. 回溯

从 `j = m` 往回跳 `prev[j]`，跳过的每个 `j`（除了 m）就是一个断点：

```cpp
for (int p = m; p > 0 && prev[p] >= 0; p = prev[p]) {
    if (p != m) cuts.push_back(p);
}
sort(cuts.begin(), cuts.end());
```

`cuts` 里是"相对于这段词"的位置，转成全句下标就是 `start + c`。

---

## 7. 手推一个例子

句子：`The book that you lent me was fascinating .`
词段：8 个词，min = 2，max = 9，breakCost = 1.5。

先算每个空隙的 `scoreGap`：

| gap | 位置 | 计算 | 分数 | gain = 分数 − 1.5 |
|---|---|---|---|---|
| 0 | The \| book | 左是限定词 −2.0 | −2.0 | −3.5 |
| 1 | book \| that | 右是引导词 +4.0 | +4.0 | **+2.5** |
| 2 | that \| you | 左是限定词 −2.0 | −2.0 | −3.5 |
| 3 | you \| lent | 无 | 0 | −1.5 |
| 4 | lent \| me | 无 | 0 | −1.5 |
| 5 | me \| was | 距标点 6 词，+0 | 0 | −1.5 |
| 6 | was \| fascinating | 距标点 7 词，+0.3 | +0.3 | −1.2 |

DP 只会选 **gap 1**（唯一正收益），结果：

```
The book | that you lent me was fascinating .
```

恰好断在定语从句前——正确。

---

## 8. 为什么要按"连续词段"处理

标点本身就是强断点。`chunk.cpp` 先把句子切成若干"连续词段"：

```cpp
while (i < toks.size()) {
    while (i < toks.size() && toks[i].kind != Token::Kind::word) ++i;  // 跳过标点
    const size_t start = i;
    while (i < toks.size() && toks[i].kind == Token::Kind::word) ++i;  // 吃掉连续词
    const size_t end = i;
    ...
}
```

每一段独立跑 DP。段与段之间天然断开，不需要模型判断。

## 9. 标点归属

DP 只在词上切，标点还留在原地。最后统一处理：

```cpp
for (size_t k = 0; k + 1 < out.size(); ++k) {
    out[k].end = out[k + 1].begin;   // 把中间的标点并入前一块
}
if (!out.empty()) out.back().end = toks.size();
```

这样不会出现"只有一个标点"的语块。

## 10. 拼回文本：`renderChunk`

```cpp
if (t.kind == Token::Kind::punctuation) {
    const bool tight = (p == "," || p == "." || p == "!" || p == "?" ||
                        p == ";" || p == ":" || p == "-" || p == "'");
    if (!tight && !s.empty()) s += ' ';
    s += p;
}
```

- 逗号、句号这类**紧贴前一个词**：`escape,` 而不是 `escape ,`
- 括号、引号这类前面加空格（简化处理）

---

## 11. 复杂度

- 每段 DP：`O(m × (max − min))`，一句话 30 词、窗口 8，约 240 次比较
- 整篇 1000 句：不到 30 万次运算，**毫秒级**

这就是为什么不需要缓存。

---

## 12. 自测

```powershell
.\x64\Debug\ChunkReader.exe --rules --json data\sample.txt
```

对照：

```
Reading is often described | as a way to escape, | yet the best books do something more useful.
A sentence can hold a memory we did not | know we had.     ← 规则版在这里断得不好
```

第二句就是 Day 9 引入模型要解决的问题。
