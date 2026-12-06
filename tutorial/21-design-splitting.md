# Day 21：文件怎么拆——规划思路

这篇不讲新功能，讲**为什么这些代码要分成这些文件**。
答辩被问"你的工程结构怎么规划的"，答案就在这里。

---

## 1. 先看结果

| 文件 | 行数 | 职责 |
|---|---|---|
| `main.cpp` | 365 | 参数解析、模式分发 |
| `chunk.cpp` | 392 | 断句、打分、DP、渲染 |
| `model.cpp` | 274 | 权重加载、特征、打分 |
| `ner.cpp` | 156 | 人名识别、边界修正 |
| `dict.cpp` | 134 | 词典加载与查询 |
| `timer.cpp` | 118 | 计时器与会话 |
| `report.cpp` | 107 | 终端报告 |
| `tagger.cpp` | 102 | 词性标注 |
| `stats.cpp` | 88 | 语料统计 |
| `tests.cpp` | 488 | 单元测试 |
| `text.cpp` | 59 | 分词 |
| 各类 `.h` | ~380 | 接口声明 |

没有一个文件超过 500 行，也没有一个文件小于 50 行（`pos.cpp` 是枚举转字符串，例外）。

---

## 2. 三条拆分原则

### ① 按"变化的原因"拆，而不是按"代码的功能"拆

判断标准不是"它做几件事"，而是**"什么情况下会改它"**。

| 模块 | 什么时候会改 |
|---|---|
| `chunk.cpp` | 打分规则、DP 参数变了 |
| `model.cpp` | 特征维度变了 |
| `report.cpp` | 报告的排版变了 |
| `dict.cpp` | 词典文件格式变了 |

四种变化互不相干 → 应该分在四个文件里。
反过来，如果两段代码**总是一起改**，那它们就该在一起。

### ② 依赖必须单向

```
text  ←  chunk  ←  model
          ↑
        ner

main → 所有模块
```

- `text.cpp` 不认识 `chunk`
- `chunk.cpp` 不认识 `main`
- `main.cpp` 认识所有人

如果 `text.cpp` 里 `#include "chunk.h"`，就说明分词逻辑里混进了切块概念，设计出问题了。

### ③ 能独立测试

`Timer` 不依赖任何其它模块：

```cpp
cr::Timer t;
t.start();
sleep(200ms);
CHECK(t.elapsedSeconds() > 0.15);
```

如果计时器代码塞在 `main.cpp` 里，这段测试根本没法写。

---

## 3. 这个项目是怎么长出来的

不是一开始就规划好的，是**按需拆**：

| 阶段 | `main.cpp` 行数 | 拆出了什么 | 触发原因 |
|---|---|---|---|
| Day 1–3 | 25 | — | 就一个 main |
| Day 4 | 105 | `text.h/cpp` | 分词函数越写越长，main 里塞不下 |
| Day 8 | ~180 | `chunk.h/cpp` | DP 算法 40 行，和 JSON 输出混在一起看不清 |
| Day 9 | ~230 | `model.h/cpp` | 136 维特征构造 60 行，污染了切块逻辑 |
| Day 10 | ~270 | `timer` `report` | 计时与输出是两件事，改颜色不该动状态机 |
| Day 13 | ~300 | `pos` `dict` `tagger` | 三个关注点：标签定义、数据、算法 |
| Day 14 | ~310 | `stats` | 统计和切块是并列关系，不是子功能 |
| Day 18 | ~330 | `ner` | 人名规则 150 行，放进 chunk 会让 DP 难读 |

**共同规律**：每次拆分都发生在"某个函数让我没法一眼看懂这个文件"的时候。

---

## 4. 判断"该不该拆"的五个信号

| 信号 | 例子 |
|---|---|
| 单文件超 300 行 | `main.cpp` 到 300 行时开始难导航 |
| 出现第二个"变化原因" | `chunk.cpp` 同时管规则和模型打分 |
| 想单独测试某段逻辑 | 计时器无法脱离 UI 测试 |
| 两个功能只靠参数区分 | `--pos` 和 `--stats` 逻辑完全独立 |
| 名字解释不清 | 文件叫 `utils.cpp` 说明它没有主题 |

---

## 5. 什么时候**不要**拆

| 反模式 | 为什么不好 |
|---|---|
| 一个函数一个文件 | 跳转成本高于收益，头文件比实现还长 |
| 为了凑行数而拆 | 模块边界模糊，评审一眼看出 |
| 提前为"以后可能复用"拆 | 需求没来之前，接口八成是错的 |
| 纯转发的包装层 | `a.cpp` 里只 `return b()`，多一层没意义 |

`pos.cpp` 只有 23 行，为什么不并进 `dict.cpp`？
因为它定义的是**枚举与命名**，`dict`、`tagger`、`ner` 都要用；
放进 `dict` 会造成"想用标签就得依赖词典"。

**拆分依据是依赖关系，不是行数。**

---

## 6. 头文件放什么

```cpp
// chunk.h
#pragma once
#include <vector>
#include "text.h"

struct Chunk { ... };            // 数据结构
struct ChunkOptions { ... };     // 配置
double scoreGap(...);            // 函数声明
std::vector<Chunk> splitSentence(...);
```

规则：

| 放头文件 | 放源文件 |
|---|---|
| `struct` / `enum` 定义 | 函数实现 |
| 函数声明 | 内部辅助函数（放匿名 namespace） |
| `inline` 小函数、模板 | 静态表（如关键词数组） |
| `constexpr` 常量 | 全局状态 |

**私有细节必须留在 .cpp 的匿名 namespace 里**：

```cpp
namespace {
bool isTerminalPunct(const Token& t) { ... }
const double kBreakCost = 1.5;
}
```

不放进头文件，外部就看不见，也就不会有人依赖它——
以后想改实现，不用担心破坏别人。

---

## 7. 拆分的代价

拆分不是免费的，会带来三类问题：

### ① 链接错误 `LNK2019`

```
error LNK2019: 无法解析的外部符号 "tokenize"
```

原因：`.h` 里声明了，但 `.cpp` 没加进项目。
解决：项目 → 添加 → 现有项，或直接改 `.vcxproj`。

### ② 头文件循环包含

```
a.h -> b.h -> a.h
```

现象：`error C2143: 语法错误`，且提示的位置莫名其妙。
解决：前置声明（`class ModelScorer;`）代替 `#include`。

`chunk.h` 就是这么做的：

```cpp
class ModelScorer;   // 只声明，不 include
struct ChunkOptions {
    const ModelScorer* model = nullptr;
};
```

### ③ 编译变慢

每个 `.cpp` 都要重新解析头文件。项目小的时候无所谓，
大到几十个模块时才需要预编译头（`pch.h`）。

---

## 8. 一次真实的拆分操作

以 `text` 拆出 `chunk` 为例：

1. **建头文件** `chunk.h`：把 `Chunk` 结构体、`splitSentence` 声明挪进去
2. **建源文件** `chunk.cpp`：把函数实现挪进去，加 `#include "chunk.h"`
3. **加进项目**：`.vcxproj` 里加 `<ClCompile Include="chunk.cpp" />`
4. **改 main**：`#include "chunk.h"`，删掉原来的实现
5. **编译**：如果报 `LNK2019`，说明第 3 步漏了
6. **跑测试**：确认行为没变

第 6 步最关键——**拆分不应该改变任何行为**。如果测试红了，
说明拆分时改动了逻辑，得回退重来。

---

## 9. 检查清单

拆分完成后问自己：

- [ ] 这个文件能用一句话说清职责吗？
- [ ] 它 `#include` 的模块比它"该依赖"的层级更低吗？
- [ ] 私有辅助函数是否都在匿名 namespace 里？
- [ ] 头文件里有没有多余的 `#include`（能用前置声明代替吗）？
- [ ] 拆完之后测试还是全绿吗？

---

## 10. 现在还能再拆哪里

以当前 `main.cpp`（365 行）为例，里面其实混了三类东西：

| 现在的位置 | 攒了哪些函数 | 建议拆到 |
|---|---|---|
| JSON 输出 | `escapeJson` / `writeJson` | `json_writer.h/.cpp` |
| 各种模式的打印 | `printLogits` / `printPos` / `printNer` / `runStats` / `runRead` | `commands.h/.cpp` |
| 输入准备 | `analyzeLine` / `collectSentences` / `chunksFor` | `pipeline.h/.cpp` |

拆完之后 `main.cpp` 只剩：解析参数 → 加载模型/词典 → 按模式调一个函数。

**为什么现在可以不拆**：

- 365 行还在可控范围（单屏能滚完）
- 没有第二个调用方，拆出去也只是"换个地方放"
- 拆分会增加 3 对头文件，答辩时需要解释的东西变多

**什么时候该拆**：当你想给 `escapeJson` 写单元测试时。
测试是"该不该拆"最硬的信号——**测不了，往往就是耦合太重**。

`tests.cpp`（488 行）同理：可以按模块拆成 `tests_text.cpp` / `tests_chunk.cpp`…
但测试文件不参与链接，拆与不拆对编译没影响，优先级最低。

---

## 11. 练习

1. 把 `main.cpp` 里的 `printNer` / `runStats` 挪到各自模块，看 main 能减到多少行。
2. 给 `chunk.h` 里所有 `#include` 做一遍"能不能换成前置声明"的检查。
3. 试着重构出 `sentence.cpp`（只管断句），看依赖图会不会出现循环。
