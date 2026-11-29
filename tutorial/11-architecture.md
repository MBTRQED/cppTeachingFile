# Day 11：整体架构（四个模式、模块依赖、怎么继续扩展）

这份文档把你现在有的全部代码串起来，方便你回答“你这个程序到底做了什么”。

---

## 1. 一句话总结

**C++ 程序把英文文章切成朗读语块，既能把结果输出成 JSON 给界面用，也能在终端里直接跟读计时。**

---

## 2. 模块依赖

```
                text.h / text.cpp          分词
                      │
                      ▼
                chunk.h / chunk.cpp        打分 + DP 切块
                   │           │
                   │           └──────────► 规则打分 scoreGap()
                   ▼
              model.h / model.cpp          加载权重、136 维特征
                   │
                   ▼
                main.cpp                   四个模式
                   │
        ┌──────────┼──────────┬─────────────┐
        ▼          ▼          ▼             ▼
    --json     --read     --logits      --rules
        │          │
        │          ▼
        │     timer.h/cpp + report.h/cpp   计时与报告
        ▼
   web/index.html（前端）
```

**依赖方向永远是单向的**：`text` 不认识 `chunk`，`chunk` 不认识 `main`。

---

## 3. 四个模式

| 命令 | 做什么 | 给谁用 |
|---|---|---|
| `--json <file>` | 输出语块 JSON | 网页版 / Tkinter |
| `--read <file>` | 终端跟读计时 | 答辩演示 |
| `--logits <file>` | 输出逐空隙分数 | 和 Python 对齐 |
| `--rules` | 强制规则打分 | 对照组实验 |

`--rules` 可以和前三个组合：

```powershell
.\x64\Debug\ChunkReader.exe --rules --json data\sample.txt
```

---

## 4. 一次调用的完整流程

以 `--json` 为例：

```
1. main 解析参数：mode = "--json"，path = "data/sample.txt"
2. 尝试加载模型（models/gap_model.txt + data/function_words.txt）
     成功 → opt.model = &model，opt.breakCost = 1.73
     失败 → 只打一行提示，继续用规则
3. 读文件 → 按行拆分 → 去掉 BOM 和 \r
4. 对每一行：
     a. tokenize(line)          → vector<Token>
     b. splitSentence(tokens)   → vector<Chunk>
     c. 每个 Chunk 渲染成字符串、数词数
5. 拼成 JSON 打到 stdout
```

---

## 5. 数据结构

```cpp
// text.h
struct Token {
    enum class Kind { word, punctuation, nonascii };
    Kind kind;
    std::string text;
    size_t pos;
};

// chunk.h
struct Chunk {
    size_t begin;    // token 下标
    size_t end;      // 半开区间
    double score;
};

struct ChunkOptions {
    int minWords = 2;
    int maxWords = 9;
    double breakCost = 1.5;
    const ModelScorer* model = nullptr;
};
```

`Chunk` 只存下标，**不存字符串**——文本在需要时才由 `renderChunk` 拼出来。
好处：同一份 token 可以同时算分数、渲染、统计，不重复存。

---

## 6. 三个“开关”体现的设计

| 设计 | 体现 |
|---|---|
| **策略模式** | `ChunkOptions.model` 为空走规则，非空走模型 |
| **降级容错** | 模型加载失败自动退回规则，程序不崩 |
| **依赖注入** | `chunk.cpp` 只依赖 `ModelScorer` 的接口，不关心它怎么加载 |

这三条都能在答辩时讲成“工程能力”。

---

## 7. 数据流：从文章到界面

```
article.txt
   │  tokenize
   ▼
[Token...]
   │  splitSentence（规则或模型 + DP）
   ▼
[Chunk...]
   │  renderChunk
   ▼
{"sentences":[{"chunks":[{"text":"...","words":4}, ...]}]}
   │
   ├─► web/index.html      拖入 JSON，渲染 + 计时
   └─► python/app.py       调 exe，直接显示
```

---

## 8. 代码量分布（截至 Day 10）

| 文件 | 行数 | 职责 |
|---|---|---|
| `main.cpp` | 191 | 参数、文件读取、四个模式分发 |
| `model.cpp` | 186 | 权重解析 + 136 维特征 |
| `chunk.cpp` | 152 | 打分 + DP + 拼接 |
| `timer.cpp` | 98 | 状态机 + 会话 |
| `report.cpp` | 84 | 终端报告 |
| `text.cpp` | 48 | 分词 |
| 四个头文件 | 102 | 接口 |
| **合计** | **873** | 目标 1500 |

还差的 627 行，建议用**单元测试**（250）+ **词典/词性**（250）+ 杂项补齐。

---

## 9. 怎么继续扩展

### 加一个模式

```cpp
// main.cpp 里
} else if (a == "--stats") {
    mode = a;
    path = argv[++i];
}

// 分发
if (mode == "--stats") printStats(lines, opt);
```

### 换打分器

只要满足 `double score(tokens, gap)` 的签名，就能塞进 `ChunkOptions.model`。

### 调切块粒度

```cpp
ChunkOptions opt;
opt.maxWords = 6;    // 切得更碎
opt.breakCost = 1.2; // 更容易断
```

不需要改 DP 代码。

---

## 10. 三个容易被问到的问题

**Q1：为什么不直接调 Python？**
答：课程要求 C++ 实现；而且 C++ 推理比启动 Python 快两个数量级（毫秒 vs 数百毫秒）。

**Q2：模型和规则哪个好？**
答：在显式标记的边界上模型明显更好（0.89 vs 0.63 的 F1）；非标记边界两者都弱，这是表层特征的天花板。

**Q3：为什么切块要 DP，不能贪心？**
答：贪心只看当前块长度，会在 `did not know` 中间硬断；DP 能全局权衡，把断点放在从句起点。

---

## 11. 下一步

1. 补测试（`tests.cpp`）：tokenize、DP、Timer、renderChunk
2. 补词典 + 词性：让规则打分器也认识名词短语
3. 写报告：架构图直接用第 2 节的图
