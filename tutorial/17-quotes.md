# Day 17：引号处理（`mergeQuotes`）

改断句时暴露了一个老问题：

```
She said, " | I will come back tomorrow. "
```

开引号自己变成了一个语块。因为**引号是标点 token**，而切块在标点处天然断开。

---

## 1. 目标

引号不应该产生断点，而应该**粘在相邻的词上**：

```
开引号 → 并到后一个词：  "I will come back tomorrow."
闭引号 → 并到前一个标点： tomorrow."
```

---

## 2. 第一版：奇偶交替（有缺陷）

```cpp
bool asciiOpen = true;
if (t.text == "\"") { opening = asciiOpen; asciiOpen = !asciiOpen; }
```

想法：ASCII 双引号按出现顺序一开一闭。

**问题一**：`"` 和 `'` 共用一个状态位，混用就错位：

```
He said "she said 'hi'."     ← ' 和 " 互相干扰
```

**问题二**：弯引号根本走不到这段代码。因为
`“` `”` 是 **nonascii token**（3 字节），不是 `punctuation`，
而合并函数只处理 `punctuation`：

```cpp
if (t.kind != Token::Kind::punctuation || !isQuote(t.text)) continue;  // 弯引号被跳过
```

结果 `“Stay here.”` 完全没被合并，仍然断成 `He said, “ | Stay here.`

---

## 3. 第二版：引号栈

```cpp
vector<string> stack;      // 尚未闭合的引号

bool opening;
auto it = find(stack.rbegin(), stack.rend(), t.text);
if (it != stack.rend()) {          // 栈里有同款 -> 闭合
    opening = false;
    stack.erase(next(it).base());
} else if (isCloseGlyph(t.text)) { // ” ’ » 一定是闭合
    opening = false;
} else {                           // 否则是开启
    opening = true;
    stack.push_back(t.text);
}
```

为什么能处理嵌套：

```
"He said 'go'." 
" → 栈空，开启    stack=["]
' → 不同款，开启  stack=[" ']
' → 找到同款，关闭 stack=["]
" → 找到同款，关闭 stack=[]
```

每种引号各记各的，互不干扰。

---

## 4. 关键修复：不限 token 类型

```cpp
// 弯引号是 nonascii token，所以不能只看 punctuation
if (!isQuote(t.text)) {
    out.push_back(t);
    continue;
}
```

只按**文本内容**判断是不是引号，不看 `kind`。
这一行修好了 `“Stay here.”` 的合并。

---

## 5. 合并动作

```cpp
if (opening) {
    if (i + 1 < toks.size()) {
        toks[i + 1].text = t.text + toks[i + 1].text;   // 并到后词
        continue;
    }
    if (!out.empty()) out.back().text += t.text;        // 没后词就退而求其次
} else {
    if (!out.empty()) {
        out.back().text += t.text;                      // 并到前一个 token
        continue;
    }
    if (i + 1 < toks.size()) toks[i + 1].text = t.text + toks[i + 1].text;
}
```

闭引号并到前一个 token 后，会出现 `."` 这种"标点 + 引号"的混合 token。
所以 `isTerminalPunct` 和 `renderChunk` 都改成**看首字符**：

```cpp
const char c0 = p.empty() ? '\0' : p[0];
const bool tight = (c0 == ',' || c0 == '.' || c0 == '!' || ...);
```

---

## 6. 效果

```
输入：He whispered, "She told me 'go away' yesterday."
输出：He whispered, | "She told | me 'go away' yesterday."
```

内外两层引号都正确配对，且没有产生断点。

---

## 7. 还剩的坑

| 情况 | 结果 |
|---|---|
| `"a "b" c"` 同款嵌套 | 无法区分，按栈会提前闭合 |
| `'tis`、`'90s` | 词首撇号被当开引号 |
| 中文全角引号 `「」『』` | 未加入识别表 |

前两个是**英文本身写法不规范**，第三个加上即可。

---

## 8. 练习

1. 把 `「」『』` 加入 `isQuote` 和闭合判断。
2. 写一个测试：连续三个引号，看栈的行为是否符合预期。
3. 思考：如果文本是 `He said "hi`（缺右引号），栈会残留一个元素，怎么在文档结束时清理？
