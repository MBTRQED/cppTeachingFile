# Day 12：单元测试（`tests.cpp`）

这份文档解释：**怎么给已经写好的代码加测试**，以及为什么这件事值得花半天。

目标不是"证明代码对"，而是**改代码的时候知道有没有改坏**。

---

## 0. 为什么现在才写

前几天一直在加功能，现在功能稳定了，加测试才有意义：

| 时机 | 问题 |
|---|---|
| 边写边测 | 接口天天变，测试跟着改，浪费时间 |
| **功能稳定后** | 测试一次写好，后面一直能用 ✅ |

你现在有 873 行代码、4 个模式，是时候上测试了。

---

## 1. 方案：加一个 `--test` 模式

不新建测试项目（VS 里要配两套配置，麻烦），直接在 `main.cpp` 里加：

```powershell
.\x64\Debug\ChunkReader.exe --test
```

输出：

```
[1/25] tokenize: 基本切分 ... OK
[2/25] tokenize: 撇号不拆 ... OK
...
全部通过 25/25
```

失败时打印期望值和实际值，退出码 1。

**好处**：不用改项目配置，测试代码和主程序一起编译。

---

## 2. 最小测试框架（30 行）

不需要 GoogleTest。三个宏就够：

```cpp
static int g_failed = 0;
static int g_total = 0;

#define CHECK(cond) do {                                        \
    ++g_total;                                                  \
    if (!(cond)) {                                              \
        ++g_failed;                                             \
        std::cout << "  FAIL " << __LINE__ << ": " #cond "\n";  \
    }                                                           \
} while (0)

#define CHECK_EQ(a, b) do {                                     \
    ++g_total;                                                  \
    auto va = (a); auto vb = (b);                               \
    if (!(va == vb)) {                                          \
        ++g_failed;                                             \
        std::cout << "  FAIL " << __LINE__ << ": "              \
                  << #a " == " #b " (实际 " << va              \
                  << " vs " << vb << ")\n";                     \
    }                                                           \
} while (0)

#define CHECK_NEAR(a, b, eps) do {                              \
    ++g_total;                                                  \
    double va = (a), vb = (b);                                  \
    if (std::fabs(va - vb) > (eps)) {                           \
        ++g_failed;                                             \
        std::cout << "  FAIL " << __LINE__ << ": "              \
                  << va << " vs " << vb << "\n";                \
    }                                                           \
} while (0)
```

要点：

| 要点 | 说明 |
|---|---|
| `do { } while (0)` | 让宏在 `if` 后面也能安全使用 |
| `#cond` | 把表达式变成字符串，失败时能看见检查的是什么 |
| `__LINE__` | 直接定位到哪一行 |
| 传值而不是传引用 | 避免宏参数被求值两次 |

---

## 3. 测什么：25 个用例

### A. 分词（8 个）

| # | 输入 | 期望 |
|---|---|---|
| 1 | `Hello, world!` | 4 个 token：Hello / , / world / ! |
| 2 | `don't stop` | 2 个：don't / stop |
| 3 | `well-known` | 1 个：well-known |
| 4 | `a  b`（两个空格） | 2 个：a / b |
| 5 | `   `（全空格） | 0 个 |
| 6 | 空字符串 | 0 个 |
| 7 | `中文。` | 2 个：中 / 文 / 。（3 个，都算 nonascii/punct） |
| 8 | `End.` | 2 个：End / . |

> 第 7 条验证 UTF-8 解码没把汉字拆开。

### B. 拼接（4 个）

| # | 输入 token | 期望 |
|---|---|---|
| 9 | `["escape", ","]` | `escape,`（逗号紧贴） |
| 10 | `["loud", "."]` | `loud.` |
| 11 | `["well", "-", "known"]` | `well-known` |
| 12 | `["(", "a", ")"]` | `( a )`（括号加空格，简化处理） |

### C. 打分与切块（6 个）

| # | 输入 | 期望 |
|---|---|---|
| 13 | `The world` | 1 块（只有 2 词，不够切） |
| 14 | `The book that you lent me` | 断在 `book \| that` |
| 15 | 12 个词无标点 | 至少 2 块（受 maxWords 约束） |
| 16 | 每块词数 | 都在 `[minWords, maxWords]` 内 |
| 17 | 输入只有标点 `...` | 0 块，不崩溃 |
| 18 | 空 token 列表 | 0 块，不崩溃 |

### D. 计时器（4 个）

| # | 操作 | 期望 |
|---|---|---|
| 19 | 新建 | `Idle`，时长 0 |
| 20 | start → 立刻 elapsed | 接近 0（< 0.1s） |
| 21 | start → sleep 0.2 → elapsed | 0.15 ~ 0.35 |
| 22 | start → pause → sleep → elapsed | 暂停后不再增长 |

> 计时测试**不能写死精确值**，只能给区间。CI 机器慢的时候会抖。

### E. 模型（3 个，可选）

| # | 输入 | 期望 |
|---|---|---|
| 23 | 加载权重 | `ready() == true` |
| 24 | 维度 | `dim() == 136` |
| 25 | 与黄金用例对比 | 误差 < 1e-4 |

第 25 条需要读 `ml/golden_cases.json`——C++ 解析 JSON 麻烦，
可以改成**从 `--logits` 输出手动比对**（Day 9 已经验证过）。

---

## 4. 一个完整用例长什么样

```cpp
static void test_tokenize_basic() {
    auto toks = tokenize("Hello, world!");

    CHECK_EQ(toks.size(), 4u);
    CHECK_EQ(toks[0].text, std::string("Hello"));
    CHECK_EQ(toks[1].text, std::string(","));
    CHECK(toks[1].kind == Token::Kind::punctuation);
    CHECK_EQ(toks[2].text, std::string("world"));
    CHECK(toks[3].kind == Token::Kind::punctuation);
}
```

注意 `CHECK_EQ(toks.size(), 4u)` 里的 `4u`——`size_t` 是无符号，
和 `int` 比较会有符号警告，加 `u` 消除。

---

## 5. 切块测试怎么写

```cpp
static void test_chunk_relative_clause() {
    auto toks = tokenize("The book that you lent me");
    ChunkOptions opt;
    opt.model = nullptr;              // 强制用规则，结果稳定
    opt.breakCost = 1.5;

    auto chunks = splitSentence(toks, opt);

    CHECK_EQ(chunks.size(), 2u);
    if (chunks.size() == 2) {
        // 第一块应该以 book 结尾，第二块从 that 开始
        CHECK_EQ(toks[chunks[0].end - 1].text, std::string("book"));
        CHECK_EQ(toks[chunks[1].begin].text, std::string("that"));
    }
}
```

**关键**：测试时固定 `opt.model = nullptr`，否则模型版本一变，测试就红了。
模型相关的行为单独测（第 25 条）。

---

## 6. 约束测试（不依赖具体答案）

有些性质比"具体切在哪"更值得测：

```cpp
static void test_chunk_length_bounds() {
    auto toks = tokenize("A very long sentence with many words and no punctuation at all here");
    ChunkOptions opt;
    opt.model = nullptr;
    auto chunks = splitSentence(toks, opt);

    for (const auto& c : chunks) {
        int words = 0;
        for (size_t i = c.begin; i < c.end; ++i) {
            if (toks[i].kind == Token::Kind::word) ++words;
        }
        CHECK(words >= opt.minWords || chunks.size() == 1);
        CHECK(words <= opt.maxWords);
    }
}
```

这种测试**不怕算法微调**，只要还满足约束就能过。

---

## 7. 计时测试要留余量

```cpp
static void test_timer_basic() {
    Timer t;
    CHECK(t.state() == TimerState::Idle);
    CHECK_NEAR(t.elapsedSeconds(), 0.0, 0.01);

    t.start();
    std::this_thread::sleep_for(std::chrono::milliseconds(200));
    const double e = t.elapsedSeconds();
    CHECK(e > 0.15 && e < 0.45);     // 给足余量
    t.stop();
}
```

**不要**写 `CHECK_NEAR(e, 0.2, 0.001)`——机器一慢就红。

---

## 8. 接入 `main`

```cpp
// main.cpp
if (mode == "--test") {
    return runTests();      // 返回 g_failed == 0 ? 0 : 1
}
```

`runTests()` 在 `tests.cpp` 里：

```cpp
int runTests() {
    run("tokenize 基本切分", test_tokenize_basic);
    run("tokenize 撇号", test_tokenize_apostrophe);
    ...
    std::cout << (g_failed ? "失败 " : "全部通过 ")
              << (g_total - g_failed) << "/" << g_total << "\n";
    return g_failed == 0 ? 0 : 1;
}
```

`run` 是个小包装，负责打印用例名：

```cpp
static void run(const char* name, void (*fn)()) {
    std::cout << "[" << name << "] ";
    fn();
    std::cout << (g_failed > before ? "FAIL\n" : "OK\n");
}
```

---

## 9. 行数估算

| 部分 | 行数 |
|---|---|
| 断言宏 + 运行框架 | 60 |
| 分词测试（8 个） | 60 |
| 拼接测试（4 个） | 30 |
| 切块测试（6 个） | 70 |
| 计时测试（4 个） | 40 |
| 模型测试（3 个） | 40 |
| **合计** | **≈ 300** |

加上 `main.cpp` 的分发，总共能补到 **1170 行左右**。

---

## 10. 验收

```powershell
.\x64\Debug\ChunkReader.exe --test
```

期望：

```
[tokenize 基本切分] OK
[tokenize 撇号] OK
...
全部通过 25/25
```

失败时看行号，直接回对应代码找问题。

---

## 11. 写测试的收获（答辩可讲）

| 收获 | 说明 |
|---|---|
| 发现隐藏 bug | 比如 `renderChunk` 对 `-` 的处理，测试一跑就暴露 |
| 敢改代码了 | 改完跑一遍，绿了就说明没弄坏 |
| 代码质量得分 | 有测试的项目和没测试的项目，观感差一档 |
