# Day 16：分号与冒号（弱句末）

只按 `.` `!` `?` 断句不够。英语长句常用分号连接两个独立子句：

```
They do not take you away from your life; they hand it back to you.
```

如果不断开，整句 20 词会被 DP 按长度硬切，切口往往很难看。

---

## 1. 把 `;` `:` 当作弱句末

```cpp
bool isTerminalPunct(const Token& t) {
    if (t.kind != Token::Kind::punctuation) return false;
    const char c = t.text[0];
    return c == '.' || c == '!' || c == '?' ||
           c == ';' || c == ':' || t.text == "…";
}
```

效果：

```
旧：They do not take you away from your life; they hand it back to you, slightly rearranged.
新：They do not take you away from your life;
    they hand it back to you, | slightly rearranged.
```

同一段文本从 5 句变成 6 句，每句独立分配长度预算。

---

## 2. 新问题：数字里的冒号

```
The train leaves at 12:30.
```

分词后是 `12` `:` `30`，冒号会让句子在中间断开，
渲染出来变成 `The train leaves at 12:` + `30.`——彻底错乱。

---

## 3. 合并数字冒号

```cpp
void mergeNumberColons(vector<Token>& toks) {
    if (toks[i].kind == Token::Kind::word && allDigits(toks[i].text) &&
        toks[i + 1].text == ":" &&
        toks[i + 2].kind == Token::Kind::word && allDigits(toks[i + 2].text)) {
        Token merged = toks[i];
        size_t j = i + 1;
        while (/* 还是 数字 : 数字 */) {
            merged.text += ":" + toks[j + 1].text;
            j += 2;
        }
        out.push_back(merged);
        i = j - 1;
    }
}
```

`12:30` 变成一个 token，冒号就再也不会参与断句。
`while` 循环让它支持 `12:30:45` 这种多级形式。

---

## 4. 判断数字要严格

```cpp
auto allDigits = [](const string& s) {
    if (s.empty()) return false;
    for (char c : s) {
        if (!isdigit(static_cast<unsigned char>(c))) return false;
    }
    return true;
};
```

注意 `isdigit` 的参数要转 `unsigned char`，
否则遇到负值（UTF-8 字节）是未定义行为。

---

## 5. 副作用检查

合并后 token 数变少，后面所有按 token 下标遍历的代码都要跟着更新：

| 位置 | 影响 |
|---|---|
| 词性标注 | 词性直接给合并后的词，没问题 |
| 断句 | 看不到冒号，正确 |
| 切块 | `12:30` 是一个"词"，不会被切开 |
| 渲染 | 直接输出 `12:30`，因为冒号已在词内 |

**渲染不用特殊处理**：`renderChunk` 对 word token 直接拼字符串。

---

## 6. 测试

```cpp
void test_number_colon() {
    auto toks = tokenize("Meet at 12:30. Then go.");
    mergeNumberColons(toks);
    auto sents = splitSentences(toks);
    CHECK_EQ(sents.size(), 2u);          // 不是 3 句
    bool found = false;
    for (const auto& t : sents[0]) if (t.text == "12:30") found = true;
    CHECK(found);
}
```

---

## 7. 还没处理的数字场景

| 形式 | 现状 |
|---|---|
| `12:30` | ✅ 已合并 |
| `3.5`（小数） | ❌ 句点仍会被当句末 |
| `1,000` | ❌ 逗号会把句子切开 |
| `2020-01-01` | ❌ 连字符分词时并进词，侥幸没事 |

这些写进报告的"局限"，也是很好的"未来工作"。

---

## 8. 练习

1. 照 `mergeNumberColons` 写一个 `mergeDecimals`，处理 `3.5`（两边都是数字的句点）。
2. 处理 `1,000`：逗号两侧都是数字时合并。
3. 想想 `12:30` 和 `Chapter 3:16` 怎么区分——能区分吗？不能的话说明什么。
