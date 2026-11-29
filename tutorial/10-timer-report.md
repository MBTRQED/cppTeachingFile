# Day 10：计时器与跟读报告（`timer.h/.cpp`、`report.h/.cpp`）

这份文档解释：**怎么统计"有效阅读时长"、怎么给每个语块单独计时、怎么输出报告**。
对应代码：`timer.h`（52 行）、`timer.cpp`（98 行）、`report.h`（12 行）、`report.cpp`（84 行）。

---

## 1. 需求

用户打开一段文章，逐块朗读，程序要告诉他：

- 总共花了多久（**不含暂停**）
- 每块用了多久
- 语速多少（WPM，words per minute）
- 哪一块最慢

难点不在“显示”，在于**时间怎么算才准**。

---

## 2. 为什么不能用 `time()`

```cpp
time_t t = time(nullptr);   // ❌ 不要用
```

`time()` 返回的是**系统时钟**，会被对时、时区、夏令时影响。
用户读着读着，系统自动校时，时间可能倒退。

正确选择：

```cpp
using Clock = std::chrono::steady_clock;   // ✅ 单调递增，不受系统时间影响
```

`steady_clock` 保证单调，适合测时长。

---

## 3. 状态机

```
        start()                pause()
 Idle ──────────> Running ──────────> Paused
                    │  ↑                 │
                    │  └── resume() ─────┘
                    │
                 stop()
                    ↓
                Finished
```

| 状态 | 含义 | `elapsedSeconds()` 返回 |
|---|---|---|
| Idle | 还没开始 | 0 |
| Running | 正在计时 | 累计 + 当前这段 |
| Paused | 暂停 | 只有累计 |
| Finished | 结束 | 累计（不再增长） |

---

## 4. 关键：暂停怎么"扣掉"

计时器只存两个东西：

```cpp
Clock::time_point runStart_;   // 本段开始的时刻
double acc_ = 0.0;             // 之前所有段累计的秒数
```

**开始 / 继续**：

```cpp
runStart_ = Clock::now();
```

**暂停**：

```cpp
acc_ += chrono::duration<double>(Clock::now() - runStart_).count();
```

**取当前时长**：

```cpp
double Timer::elapsedSeconds() const {
    if (state_ == TimerState::Running) {
        return acc_ + chrono::duration<double>(Clock::now() - runStart_).count();
    }
    return acc_;
}
```

> 暂停期间 `state_` 不是 Running，所以只返回 `acc_`——**暂停的时间天然不计入**，不需要额外减法。

---

## 5. 每个语块的用时怎么算

朴素做法是"每块开始时记一个起点"，但那样要维护很多变量。
更简单的是**增量法**：只记"上一块结束时的累计时间"。

```cpp
double lastMark_ = 0.0;   // 上一块结束时的累计秒数

bool ReadingSession::next() {
    const double now = timer_.elapsedSeconds();
    chunkSeconds_.push_back(now - lastMark_);   // 这一块用了多久
    lastMark_ = now;
    ++index_;
    ...
}
```

第一块：`now - 0` = 从开始到按第一次回车的时长 ✅
第二块：`now2 - now1` ✅

**好处**：不需要给每块单独开计时器，一个全局计时器就够。

---

## 6. WPM 公式

```cpp
double ReadingSession::wpm() const {
    const double sec = timer_.elapsedSeconds();
    if (sec < 0.1) return 0.0;          // 防除零
    return readWords() * 60.0 / sec;
}
```

- `readWords()` 只统计**已完成**的块，不是全文词数
- `sec` 是有效时长（已扣暂停）

例：读了 41 个词，用了 20 秒 → `41 × 60 / 20 = 123 WPM`。

正常朗读速度：

| 水平 | WPM |
|---|---|
| 慢 | 100–120 |
| 正常 | 130–150 |
| 快 | 160–180 |

---

## 7. 跟读流程（`main.cpp` 的 `runRead`）

```
1. 把全文切成 chunk 列表（每块带 text 和词数）
2. 打印标题，等第一次回车 → 此刻开始计时
3. 循环：
     a. 打印当前块 [3/7] xxx
     b. 等回车
     c. 记录这一块用时，前进
4. 结束后打印报告
```

`q` 可以提前结束；`Ctrl+Z`（EOF）也会优雅收尾。

代码里对 EOF 的处理：

```cpp
if (!getline(cin, input)) { session.finish(); break; }
```

---

## 8. 彩色输出：ANSI 转义

终端里用转义序列控制颜色：

| 序列 | 效果 |
|---|---|
| `\033[1m` | 加粗 |
| `\033[2m` | 变暗 |
| `\033[36m` | 青色 |
| `\033[32m` | 绿色 |
| `\033[0m` | 重置 |

Windows 10 以前的控制台默认不支持，需要打开 VT 模式：

```cpp
void enableAnsi() {
#ifdef _WIN32
    HANDLE h = GetStdHandle(STD_OUTPUT_HANDLE);
    DWORD mode = 0;
    GetConsoleMode(h, &mode);
    SetConsoleMode(h, mode | ENABLE_VIRTUAL_TERMINAL_PROCESSING);
#endif
}
```

**注意**：这个开关只影响控制台，不影响 stdout 重定向到文件——
所以 JSON 输出不会被颜色码污染。

---

## 9. 报告长什么样

```
=== 阅读报告 ===
语块 7 | 词数 41 | 有效时长 18.4s | 语速 134 WPM

逐块用时：
  #1    2.3s   4 词  Reading is often described
  #2    3.1s   5 词  as a way to escape,
  ...
平均每块 2.6s，最慢 #2（3.1s）
```

三个数字最有价值：

| 指标 | 说明 |
|---|---|
| 有效时长 | 真实阅读时间，不含暂停 |
| WPM | 和标准语速对比 |
| 最慢块 | 定位难点（长从句、生词多） |

“最慢块”是产品里最有用的信息——它告诉用户**哪里卡住了**。

---

## 10. 为什么把 Timer 和 Session 分开

| 类 | 职责 |
|---|---|
| `Timer` | 只管时间：开始/暂停/停止/取时长 |
| `ReadingSession` | 管语块：当前第几块、每块多久、WPM |

好处：

- `Timer` 可以单独测试（不依赖语块）
- 以后要做"整篇模式"（不分块），只用 `Timer` 就够了

这是**单一职责原则**的具体应用，答辩时可以作为“设计”部分讲。

---

## 11. 自测

```powershell
.\x64\Debug\ChunkReader.exe --read data\sample.txt
```

按提示操作：

1. 回车开始
2. 读一块，回车
3. 再读一块，回车
4. ……
5. 读完后自动出报告

**验证点**：

- 中途按 `Ctrl+Z` 或输入 `q` → 也能出报告，不崩
- 报告里的"有效时长"应该和手机秒表接近（误差 < 0.2s）

---

## 12. 可扩展方向（写进报告的“未来工作”）

| 方向 | 做法 |
|---|---|
| 语速曲线 | 把每块 WPM 画成折线，看节奏是否均匀 |
| 与目标语速对比 | 设定 140 WPM，标出偏快/偏慢的块 |
| 历史记录 | 每次结果存 CSV，看长期进步 |
| 停顿检测 | 统计"块间停留时间"，分析犹豫处 |
