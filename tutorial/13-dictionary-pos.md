# Day 13：词典与词性标注（`pos` / `dict` / `tagger`）

前面切块只靠"字符串匹配"：右词在不在 `that/which/because` 列表里。
这一篇给每个词标上**词性**，让规则能覆盖词表之外的词。

---

## 1. 为什么要词性

规则版遇到 `The quiet power of reading` 只能靠长度硬切。
有了词性就能说：

```
The/DET quiet/ADJ power/NOUN of/PREP reading/NOUN
```

"限定词 + 形容词 + 名词" 是一个名词短语，内部不该断。

---

## 2. 词性标签集：13 类就够

```cpp
enum class Pos {
    DET, ADJ, NOUN, VERB, ADV, PREP, PRON,
    CONJ, AUX, NUM, PART, PUNCT, UNK
};
```

不追求语言学完备，只保留**和断句有关**的类别。
`posName()` 负责转成可打印的字符串。

---

## 3. 词典文件从哪来

不用手写。树库（UD EWT）里每个词都带 UPOS 标注，
统计"每个词最常出现的标签"，导出一份 TSV：

```
that	SCONJ
book	NOUN
reading	NOUN
```

约 14,900 条，196 KB。生成脚本很直接：

```python
counts[word][upos] += 1
pos = counts[word].most_common(1)[0][0]
```

> 只保留纯字母词（正则 `[a-z][a-z'\-]*`），过滤掉 `"`、`#s`、`$ervice` 这类噪声。

---

## 4. 加载：三个必须处理的细节

```cpp
bool Lexicon::load(const string& path, string& err) {
    ...
    while (getline(in, line)) {
        if (!line.empty() && line.back() == '\r') line.pop_back();   // ① CRLF
        if (lineno == 1 && ...BOM...) line.erase(0, 3);              // ② BOM
        const size_t tab = line.find('\t');                          // ③ 制表符
        ...
    }
}
```

| 细节 | 不处理的后果 |
|---|---|
| `\r` | 最后一条的词性变成 `NOUN\r`，映射失败 |
| BOM | 第一个词变成 `\ufeffthat`，永远查不到 |
| `\t` 分割 | 用空格分割会把 `a.m` 拆开 |

**BOM 这个坑真的会咬人**：之前词表带 BOM，F1 从 0.65 掉到 0.57。

---

## 5. UPOS → 简化标签

```cpp
Pos mapUpos(const string& tag) {
    if (tag == "PROPN") return Pos::NOUN;   // 专有名词并入名词
    if (tag == "ADP")   return Pos::PREP;   // 介词
    if (tag == "SCONJ" || tag == "CCONJ") return Pos::CONJ;
    ...
}
```

注意 `PROPN → NOUN` 会**丢掉"专有名词"这个信息**，
后面做人名识别时又得单独补回来（见 Day 18 的 `isProper`）。

---

## 6. 查表之外：后缀兜底

词典不可能覆盖所有词。查不到时按后缀猜：

| 后缀 | 猜成 |
|---|---|
| `-tion -ment -ness -ity -ance` | NOUN |
| `-ous -ful -ive -able -less` | ADJ |
| `-ize -ise -ify` | VERB |
| `-ing -ed`（长度 > 5） | VERB |
| `-ly`（长度 > 5） | ADV |

准确率大概七成，但**比 UNK 强**——UNK 等于没信息。

---

## 7. 上下文修正

后缀会误判，用邻词纠偏（`tagger.cpp`）：

```cpp
if (prev == Pos::DET) {
    if (p == Pos::VERB || p == Pos::UNK) p = Pos::NOUN;   // "a book"
} else if (prev == Pos::PREP) {
    if (p == Pos::VERB || p == Pos::UNK) p = Pos::NOUN;   // "of reading"
} else if (prev == Pos::AUX && p == Pos::UNK) {
    p = Pos::VERB;                                        // "is running"
}
```

规则少而有效，因为**冠词后面几乎不可能是动词**。

---

## 8. 给 Token 加字段

```cpp
struct Token {
    enum class Kind { word, punctuation, nonascii };
    Kind kind;
    std::string text;
    size_t pos;
    Pos tag = Pos::UNK;      // 新增：由 PosTagger 填充
};
```

命名注意：已有 `pos` 表示**字节位置**，所以词性字段叫 `tag`，别撞名。

---

## 9. 接入

```cpp
auto toks = tokenize(line);
mergeAbbreviations(toks);
mergeQuotes(toks);
if (g_tagger) g_tagger->tag(toks);     // 词典没加载就跳过
```

`g_tagger` 为空时程序照常工作，只是所有 tag 都是 UNK。

---

## 10. 验收

```powershell
.\x64\Debug\ChunkReader.exe --pos data\sample.txt
```

期望输出：

```
Reading/VERB is/AUX often/ADV described/VERB as/PREP a/DET way/NOUN ...
```

**错误是正常的**：`Reading` 会被标成 VERB（动名词），`loud` 会被标成 ADV。
这些正是报告里"局限"章节的素材。

---

## 11. 练习

1. 把 `guessBySuffix` 里的 `-ly → ADV` 改成"先查词典，查不到才猜"，对比 `--pos` 输出变化。
2. 给 `tagger.cpp` 加一条规则：`prev == Pos::ADJ && p == Pos::UNK → NOUN`，看能不能救回 `quiet power`。
3. 统计 `--pos` 里 UNK 的比例，想想怎么降低。
