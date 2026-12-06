# C++ 语块阅读器 · 教学文件

一个 **三周从零** 的 C++ 大作业实战教程：用 C++ 做一个「英文语块切分 + 阅读计时」程序，
前端用 Python 展示，中间用 JSON 打通。

> 每天一课，做完把结果反馈给老师/助教，确认后再进下一课。

---

## 最终你会做出什么

```
输入：一段英文
   ↓
C++ 引擎：分词 → 词性 → 语块切分（DP）→ 计时
   ↓
JSON
   ↓
Python 界面：语块高亮、逐块计时、WPM 报告
```

---

## 目录

| 文件 | 内容 | 状态 |
|---|---|---|
| [tutorial/00-roadmap.md](tutorial/00-roadmap.md) | 三周作战地图、每日任务、检查点 | ✅ |
| [tutorial/01-hello.md](tutorial/01-hello.md) | Day 1：装 VS、写第一个程序、看懂编译错误 | ✅ |
| [tutorial/02-read-file.md](tutorial/02-read-file.md) | Day 2：读文件、统计行数/字符数 | ✅ |
| [tutorial/03-tokenize.md](tutorial/03-tokenize.md) | Day 3：分词、Token 结构体 | ✅ |
| [tutorial/04-split-files.md](tutorial/04-split-files.md) | Day 4：拆成 `text.h` / `text.cpp`，理解多文件工程 | ✅ |
| [tutorial/05-json-output.md](tutorial/05-json-output.md) | Day 5：输出 JSON，打通 Python | ✅ |
| [tutorial/06-python-ui.md](tutorial/06-python-ui.md) | Day 6：60 行 Tkinter 界面 | ✅ |
| [tutorial/07-week1-review.md](tutorial/07-week1-review.md) | Day 7：复盘、入库、数行数 | ✅ |
| [tutorial/08-scorer-dp.md](tutorial/08-scorer-dp.md) | Day 8：规则打分 + 动态规划切块 | ✅ |
| [tutorial/09-model-inference.md](tutorial/09-model-inference.md) | Day 9：把训练好的模型接进 C++（136 维特征） | ✅ |
| [tutorial/10-timer-report.md](tutorial/10-timer-report.md) | Day 10：计时器状态机 + 跟读报告 | ✅ |
| [tutorial/11-architecture.md](tutorial/11-architecture.md) | Day 11：整体架构、四个模式、扩展方式 | ✅ |
| [tutorial/12-unit-tests.md](tutorial/12-unit-tests.md) | Day 12：单元测试（25 个用例、断言宏） | ✅ |
| [tutorial/13-dictionary-pos.md](tutorial/13-dictionary-pos.md) | Day 13：词典与词性标注 | ✅ |
| [tutorial/14-stats.md](tutorial/14-stats.md) | Day 14：语料统计 | ✅ |
| [tutorial/15-sentence-splitting.md](tutorial/15-sentence-splitting.md) | Day 15：句内断句、缩写合并、`-o` 输出 | ✅ |
| [tutorial/16-strong-punct.md](tutorial/16-strong-punct.md) | Day 16：分号/冒号与数字冒号 | ✅ |
| [tutorial/17-quotes.md](tutorial/17-quotes.md) | Day 17：引号合并与嵌套 | ✅ |
| [tutorial/18-ner.md](tutorial/18-ner.md) | Day 18：人名识别与边界修正 | ✅ |
| [tutorial/19-web-highlight.md](tutorial/19-web-highlight.md) | Day 19：网页荧光笔渲染 | ✅ |
| [tutorial/20-model-iteration.md](tutorial/20-model-iteration.md) | Day 20：模型迭代与实验方法 | ✅ |
| [tutorial/21-design-splitting.md](tutorial/21-design-splitting.md) | Day 21：文件怎么拆——规划思路 | ✅ |

---

## 进度

- [x] **Day 1** — Hello World、`C2059` / `LNK2019` 错误识别
- [x] **Day 2** — `ifstream` + `getline`，能统计行数与字符数
- [x] **Day 3** — 分词（`Token` 结构体 + 状态机）
- [x] **Day 4** — 拆分 `text.h` / `text.cpp`
- [x] **Day 5** — 输出 JSON
- [x] **Day 6** — Python 界面
- [x] **Day 7** — 复盘与入库
- [x] **Day 8** — 规则打分 + DP 切块
- [x] **Day 9** — 模型推理（C++ 与 Python 逐位一致）
- [x] **Day 10** — 计时器 + 跟读报告
- [x] **Day 11** — 架构总览
- [x] **Day 13** — 词典与词性标注
- [x] **Day 14** — 语料统计
- [x] **Day 15** — 句内断句与文件输出
- [x] **Day 16** — 分号/冒号断句
- [x] **Day 17** — 引号合并
- [x] **Day 18** — 人名识别
- [x] **Day 19** — 网页荧光笔渲染
- [x] **Day 20** — 模型迭代与实验方法
- [x] **Day 21** — 文件拆分与规划

---

## 怎么用这份教程

1. 按顺序读，**不要跳课**
2. 每课都有「验收标准」，全部打勾才往下走
3. 卡住超过 30 分钟，把**完整报错**发出来
4. 每天结束在代码仓库里 commit 一次

---

## 三条铁律

| # | 规则 |
|---|---|
| 1 | 每一步都运行一次，不要写完 200 行才编译 |
| 2 | 报错先看**第一条**，后面的多半是连锁反应 |
| 3 | 卡住 30 分钟就问，别硬耗一晚上 |

---

## 环境

- Windows 10/11
- Visual Studio 2026 Community（工作负载：使用 C++ 的桌面开发）
- Python 3.8+（只用标准库 tkinter）
- Git 2.x
