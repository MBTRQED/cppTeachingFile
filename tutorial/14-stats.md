# Day 14：语料统计（`stats`）

功能写完了，但报告里需要"我的系统切出来的块长分布是什么样的"。
这一篇加一个 `--stats` 模式，把数字算出来。

---

## 1. 要统计什么

| 指标 | 用途 |
|---|---|
| 句子数 / 语块数 / 词数 | 报告"数据概览" |
| 最短 / 最长 / 平均块长 | 证明长度约束生效 |
| 块长直方图 | 看分布是否合理 |
| 词性分布 | 看语料构成 |

---

## 2. 数据结构

```cpp
struct ChunkStats {
    int sentences = 0;
    int chunks = 0;
    int words = 0;

    int minChunk = 0;
    int maxChunk = 0;
    double avgChunk = 0.0;

    int hist[11] = { 0 };      // 下标 i 表示 i+1 词；10 表示 11+ 词
    int posCount[13] = { 0 };  // 下标是 Pos 枚举值
};
```

**直方图用定长数组**而不是 `map`：块长上限就是 `maxWords`，多出来的进"11+"桶。

---

## 3. 累加函数

```cpp
void accumulate(ChunkStats& st, const vector<Token>& toks,
                const vector<Chunk>& chunks) {
    ++st.sentences;

    for (const auto& t : toks) {
        if (t.kind != Token::Kind::word) continue;   // 标点不计入词性
        ++st.posCount[static_cast<int>(t.tag)];
    }

    st.chunks += static_cast<int>(chunks.size());
    for (const auto& c : chunks) {
        const int w = wordsIn(toks, c.begin, c.end);
        ...
        const int bucket = (w >= 11) ? 10 : (w - 1);
        ++st.hist[bucket];
    }
}
```

两个设计点：

1. **chunks 由调用方算好再传进来**。因为 Day 18 加人名合并后，
   统计要用"最终切块结果"，而不是 `splitSentence` 的中间结果。
2. 词性只统计 `word`，否则标点会把 `PUNCT` 计数撑爆。

---

## 4. 平均块长的浮点陷阱

```cpp
const double avg = st.chunks > 0
                 ? static_cast<double>(st.words) / st.chunks
                 : 0.0;
```

如果写成 `st.words / st.chunks`（两个 int），结果是**整数除法**，
5.12 会变成 5。这是 C++ 最经典的坑之一，一定要显式转 `double`。

---

## 5. 打印

```cpp
cout << "句子 " << st.sentences
     << " | 语块 " << st.chunks
     << " | 词数 " << st.words << "\n";
```

直方图只打印**非零桶**，否则 11 行里大半是 `0`，难看。

---

## 6. 实测

```powershell
.\x64\Debug\ChunkReader.exe --stats data\sample.txt
```

```
=== 统计: data\sample.txt ===
句子 4 | 语块 8 | 词数 41
块长: 最短 2 词, 最长 8 词, 平均 5.12 词

块长分布:
  2 词 : 1
  4 词 : 3
  5 词 : 1
  6 词 : 1
  8 词 : 2

词性分布:
  DET : 6
  ADJ : 3
  NOUN : 7
  ...
```

这张表可以直接贴进报告的"数据统计"章节。

---

## 7. 这组数字能说明什么

| 现象 | 说明 |
|---|---|
| 最长 8 词 ≤ 上限 9 | 长度约束生效 |
| 平均 5.12 词 | 落在 4–6 的"舒适朗读区间" |
| 2 词块存在 | `minWords` 允许，且标点分段会产生短块 |

如果发现最长块 **超过** `maxWords`，一定是 DP 或边界修正写错了。

---

## 8. 练习

1. 加一个"中位数块长"字段，用 `sort` + 取中间值实现。
2. 加一个"每句平均块数"，看看长句是不是被切得更碎。
3. 把直方图输出成 CSV，方便丢进 Excel 画图。
