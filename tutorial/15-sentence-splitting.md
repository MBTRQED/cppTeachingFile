# Day 15：句内断句（`splitSentences`）

之前的假设是"一行 = 一句话"。真实文章一个段落好几句，一行可能有 3 句——
切块就会把整段当成一个超长句，DP 只能按 9 词硬切。

---

## 1. 现象

输入：一段 3 句 + 一段 2 句。

```
旧输出：2 个"句子"（第一段 9 块）
新输出：7 句
```

原因：`main` 里对每行调用一次 `splitSentence`，从没按 `.` `!` `?` 断开。

---

## 2. 断句函数

```cpp
vector<vector<Token>> splitSentences(const vector<Token>& toks) {
    vector<vector<Token>> out;
    vector<Token> cur;

    for (size_t i = 0; i < toks.size(); ++i) {
        cur.push_back(toks[i]);
        if (!isTerminalPunct(toks[i])) continue;

        // 句末标点后的右引号/右括号归入同一句
        while (i + 1 < toks.size() && isClosingQuote(toks[i + 1])) {
            cur.push_back(toks[++i]);
        }

        out.push_back(cur);
        cur.clear();
    }
    ...
}
```

三个要点：

1. **标点归前一句**，不是新句子的开头。
2. **右引号跟随后标点**：`He said "Go."` 里 `."` 要算进同一句。
3. **末尾没有句末标点**的一段，只要含实词也要保留（否则最后一句会丢）。

---

## 3. 终止标点判断

```cpp
bool isTerminalPunct(const Token& t) {
    if (t.kind != Token::Kind::punctuation) return false;
    const char c = t.text[0];          // 看首字符，因为可能带着右引号
    return c == '.' || c == '!' || c == '?' || c == ';' || c == ':' || t.text == "…";
}
```

为什么看**首字符**而不是整串比较？
因为 Day 17 的引号合并会把 `."` 合成一个 token，整串比较就匹配不上了。

---

## 4. 缩写不能拆句

`Dr. Smith` 里的 `.` 不是句末。先做一遍**合并**：

```cpp
void mergeAbbreviations(vector<Token>& toks) {
    if (toks[i].kind == Token::Kind::word &&
        toks[i + 1].kind == Token::Kind::punctuation &&
        toks[i + 1].text == "." &&
        (isAbbreviation(toks[i].text) || isInitial(toks[i]))) {
        Token merged = toks[i];
        merged.text += ".";        // Dr + . -> "Dr."
        out.push_back(merged);
        ++i;                       // 跳过句点
    }
}
```

包含两张表：

| 表 | 内容 |
|---|---|
| 缩写词 | `mr mrs ms dr prof st jr sr vs etc fig no vol inc ltd`… |
| 单字母 | `J.` `K.` 这类人名首字母 |

**顺序很重要**：先合并缩写，再做引号合并，最后才断句。

---

## 5. 处理顺序

```
tokenize
  → mergeAbbreviations   （Dr. / J.）
  → mergeNumberColons    （12:30，见 Day 16）
  → mergeQuotes          （引号并入邻词，见 Day 17）
  → 词性标注
  → splitSentences
  → splitSentence（DP 切块）
```

顺序错了会互相破坏。比如先引号合并再缩写合并，
`"Dr` 就不是 `dr` 了，缩写识别失败。

---

## 6. 顺带：`-o` 直接写文件

以前只能用 PowerShell 重定向，而 Windows PowerShell 5.1 的 `>`
默认写 **UTF-16**，前端读不了。加一个参数：

```powershell
.\x64\Debug\ChunkReader.exe --json data\sample.txt -o out.json
```

```
[输出] 已写入 out.json（UTF-8 无 BOM）
```

实现只有几行：

```cpp
ofstream out(outPath, ios::binary);
writeJson(out, sents, opt);
```

`ios::binary` 防止 Windows 把 `\n` 变成 `\r\n`。

---

## 7. 验收

```powershell
.\x64\Debug\ChunkReader.exe --json data\paragraph.txt
```

应该看到 `sentences` 数量等于真实句子数（不是行数）。

加一个测试用例：

```cpp
void test_sentences_basic() {
    auto toks = tokenize("One. Two! Three?");
    CHECK_EQ(splitSentences(toks).size(), 3u);
}
```

---

## 8. 练习

1. 处理省略号 `...`（三个点会被切成三个 `.` token）。
2. 处理换行缩进：段落首行缩进的两个空格不该影响分词。
3. 加一个"最长句"警告：某句词数 > 60 时打印提示。
