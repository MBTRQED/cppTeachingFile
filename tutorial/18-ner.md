# Day 18：人名识别（`ner`）

为什么要在切块系统里做人名识别？两个实际理由：

1. **人名不该被切开**：`John | Smith` 是明显错误的朗读停顿
2. 人名是英语朗读的难点（重音、连读），值得单独标出来

---

## 1. 只靠"大写"不够

第一版规则：连续两个**大写且词典里没有**的词 → 人名。

```cpp
bool isUnknownCap(const Token& t, const Lexicon* lex) {
    return isCapWord(t) && !lex->has(t.text);
}
```

结果 `John Smith` 完全没识别出来——
因为 `john`、`smith` 都在词典里（树库语料里出现太多次）。

**问题根源**：Day 13 把 `PROPN` 映射成了 `NOUN`，丢掉了"专有名词"信息。

---

## 2. 补回 PROPN 信息

```cpp
// dict.h
bool isProper(const std::string& word) const;

// dict.h private
std::unordered_map<std::string, bool> proper_;

// dict.cpp 加载时
map_[word] = mapUpos(tag);
proper_[word] = (tag == "PROPN");
```

然后判定条件变成：

```cpp
bool isProperCandidate(const Token& t, const Lexicon* lex) {
    if (!isCapWord(t)) return false;
    if (lex == nullptr) return true;
    if (lex->isProper(t.text)) return true;   // 词典说它是专有名词
    return !lex->has(t.text);                 // 或者词典里根本没有
}
```

这样 `John`（词典里有，且标 PROPN）也能命中。

---

## 3. 两条规则

| 规则 | 例子 | 实现 |
|---|---|---|
| 称谓 + 名字 | `Mr. Smith`、`Dr. Lee` | 称谓表 13 个词 |
| 句中连续专有名词 | `met John Smith` | 2～3 个大写专有名词 |

**为什么要求"句中"**：句首的大写词可能只是句子第一个词（`Reading is...`），
单看大小写没有信息量。

```cpp
bool atSentenceStart(const vector<Token>& toks, size_t i) {
    for (size_t k = i; k > 0; --k) {
        const Token& prev = toks[k - 1];
        if (prev.kind == Token::Kind::word) return false;
        if (isTerminal(prev)) return true;
    }
    return true;
}
```

---

## 4. 排除机构名

`Oxford University` 会被"两个大写专有名词"误伤。加一张黑名单：

```cpp
const set<string>& orgWords() {   // university street road city river inc ltd ...
```

匹配到就中断，不继续吃词。

---

## 5. 数据结构

```cpp
enum class EntityType { Person };

struct Entity {
    size_t begin;    // token 起点
    size_t end;      // 半开区间
    EntityType type;
};
```

用 token 下标而不是字符下标，和 `Chunk` 保持同一套坐标。

---

## 6. 关键：边界"吸附"而不是"合并"

最直觉的做法是把落在人名内部的相邻两块合并。但实测出问题：

```
I met John Smith and Mary Watson at the station yesterday.
合并后：12 个词一块   ← 超过 maxWords = 9
```

正确做法是**移动边界**：

```cpp
if (cut > e.begin && cut < e.end) {          // 边界落在实体内部
    size_t newCut = e.begin;                  // 优先挪到实体起点
    if (wordsIn(toks, out[k].begin, e.begin) < minWords) {
        newCut = e.end;                       // 左边太短就挪到终点
    }
    out[k].end = newCut;
    out[k + 1].begin = newCut;
}
```

效果：

```
I met John Smith and | Mary Watson at the station yesterday.
块长: [5, 6]      ← 既没拆人名，也没超长
```

---

## 7. 接入切块

```cpp
vector<Chunk> chunksFor(const vector<Token>& toks, const ChunkOptions& opt) {
    auto chunks = splitSentence(toks, opt);
    auto ents = findPersons(toks, g_lex);
    if (!ents.empty()) chunks = snapAcrossEntities(chunks, ents, opt.minWords, toks);
    return chunks;
}
```

所有用到切块的地方（`--json` / `--read` / `--stats`）统一走这个函数，
保证行为一致。

---

## 8. 输出

```powershell
.\x64\Debug\ChunkReader.exe --ner data\names.txt
```

```
PERSON  [Mr. Smith]      tokens 0..2
PERSON  [Dr. Lee]        tokens 6..8
PERSON  [John Smith]     tokens 2..4
PERSON  [Mary Watson]    tokens 5..7
PERSON  [George Orwell]  tokens 5..7
共 5 个人名
```

---

## 9. 已知限制

| 限制 | 原因 |
|---|---|
| 句首单个名字不识别 | `Smith went home.` 与普通首词无法区分 |
| `Paris Hilton` 类歧义 | 地名 + 人名同形 |
| 中文人名不支持 | 只处理拉丁字母大写 |

---

## 10. 练习

1. 加"全大写缩写"识别：`JFK`、`NASA`（连续大写字母且长度 ≥ 2）。
2. 加"称谓 + 姓"的扩展：`the President`、`Queen Elizabeth`。
3. 统计一篇真实文章的人名召回率，手工标注 20 句做对比。
