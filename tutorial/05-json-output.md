# Day 5：输出 JSON（打通 Python 的关键一步）

**目标**：让程序支持 `chunkreader --json data/sample.txt`，把分析结果以合法 JSON
输出到标准输出，Python 能直接解析。

用时：约 2.5 小时。

---

## 5.0 为什么是 JSON

你的 C++ 程序要学会和别的程序说话。最通用的方式就是：**输出一段结构化文本**。

Python 端拿到这段 JSON，就能画界面、算指标、存数据库。

```
chunkreader.exe --json article.txt   →  stdout  →  Python 解析
```

这就是"引擎 + 外壳"架构的地基。

---

## 5.1 先定输出长什么样

不用贪多，先定最小结构：

```json
{
  "sentences": [
    {
      "chunks": [
        { "text": "The quiet power of reading", "words": 5 },
        { "text": "is often described", "words": 3 },
        { "text": "as a way to escape .", "words": 6 }
      ]
    }
  ]
}
```

三条硬要求：

1. **UTF-8**，不带 BOM
2. **stdout 里只有 JSON**，任何调试信息都走 `stderr`
3. 字符串里的 `"`、`\`、换行必须转义

---

## 5.2 第一步：认识 `argc` / `argv`

```cpp
int main(int argc, char** argv) {
    // argc = 参数个数（含程序名）
    // argv[0] = "chunkreader.exe"
    // argv[1] = "--json"
    // argv[2] = "data/sample.txt"
}
```

`argc` 至少是 1。访问 `argv[i]` 前必须确认 `i < argc`，否则越界崩溃。

---

## 5.3 第二步：写一个转义函数

JSON 里不能直接出现换行和控制字符，必须转义：

| 原字符 | 转义后 |
|---|---|
| `"` | `\"` |
| `\` | `\\` |
| 换行 | `\n` |
| 制表符 | `\t` |
| 其它控制字符 | `\u00XX` |

```cpp
#include <cstdio>

std::string escapeJson(const std::string& s) {
    std::string out;
    out += '"';
    for (char ch : s) {
        unsigned char c = static_cast<unsigned char>(ch);
        switch (ch) {
            case '"':  out += "\\\""; break;
            case '\\': out += "\\\\"; break;
            case '\n': out += "\\n";  break;
            case '\t': out += "\\t";  break;
            case '\r': out += "\\r";  break;
            default:
                if (c < 0x20) {
                    char buf[8];
                    std::snprintf(buf, sizeof(buf), "\\u%04x", c);
                    out += buf;
                } else {
                    out += ch;          // 中文等 UTF-8 字节原样透传
                }
        }
    }
    out += '"';
    return out;
}
```

**测试它**：

```cpp
cout << escapeJson("He said \"hi\"") << endl;
// 输出: "He said \"hi\""
```

---

## 5.4 第三步：拼 JSON

先做一个最简版：把每行文本原样包成"一个语块"。

```cpp
void printJson(const std::vector<std::string>& lines) {
    cout << "{\"sentences\":[";
    for (size_t i = 0; i < lines.size(); ++i) {
        if (i > 0) cout << ',';
        cout << "{\"chunks\":[";
        cout << "{\"text\":" << escapeJson(lines[i]) << ",\"words\":1}";
        cout << "]}";
    }
    cout << "]}" << endl;
}
```

**逗号是最容易错的地方**：每一段之间要逗号，最后一段不要。
用 `if (i > 0) cout << ',';` 这个模式，比"判断是不是最后一个"更不容易出错。

---

## 5.5 第四步：接命令行

```cpp
int main(int argc, char** argv) {
    if (argc < 3 || string(argv[1]) != "--json") {
        cerr << "用法: chunkreader --json <文件>" << endl;
        return 2;
    }

    ifstream in(argv[2]);
    if (!in) {
        cerr << "打不开文件: " << argv[2] << endl;
        return 2;
    }

    vector<string> lines;
    string line;
    while (getline(in, line)) {
        if (!line.empty() && line.back() == '\r') line.pop_back();
        if (!line.empty()) lines.push_back(line);
    }

    printJson(lines);
    return 0;
}
```

注意这里用 `cerr` 而不是 `cout` 报错——**stdout 只能有 JSON**。

---

## 5.6 第五步：验证

### 方法 A：重定向到文件

```bat
build\Release\chunkreader.exe --json data\sample.txt > out.json
```

### 方法 B：用 Python 校验（推荐）

```bat
python -c "import json;d=json.load(open('out.json',encoding='utf-8'));print('OK', len(d['sentences']))"
```

能打印 `OK 4` 就说明 JSON 合法。

### 方法 C：在线校验

把 `out.json` 内容贴到 jsonlint.com，能解析就对了。

---

## 5.7 Windows 上的一个坑：换行

如果你用 `>` 重定向，Windows 默认会把 `\n` 变成 `\r\n`，JSON 里就会混进 `\r`。

两个处理方式：

1. **不管它**——`json.load` 能容忍 `\r`
2. **加一行代码**（推荐，输出更干净）：

```cpp
#ifdef _WIN32
#include <fcntl.h>
#include <io.h>

int main() {
    _setmode(_fileno(stdout), _O_BINARY);   // 禁止 \n 自动转 \r\n
    ...
}
#endif
```

---

## 5.8 常见错误

| 现象 | 原因 |
|---|---|
| Python 报 `Expecting value` | stdout 里混了调试输出 |
| Python 报 `Invalid control character` | 字符串里有未转义的换行 |
| 中文变问号 | 文件不是 UTF-8，或控制台代码页不对 |
| 最后多一个逗号 | `{"a":1,"b":2,}` 不合法，检查逗号逻辑 |
| 输出为空 | 文件路径不对，或 `argc` 判断写反 |

---

## 5.9 验收清单

- [ ] `chunkreader --json data/sample.txt` 输出一段 JSON
- [ ] 用 Python `json.load` 能解析
- [ ] 文件里有引号、逗号的句子不会破坏 JSON
- [ ] 文件不存在时返回非零退出码，并打印中文错误
- [ ] `git commit -m "Day5: 输出 JSON"`

---

## 5.10 今天的思考题

1. 为什么错误信息必须走 `stderr` 而不是 `stdout`？
2. 如果语块文本里出现 `"`，不做转义会发生什么？用 Python 验证一下。
3. 退出码 0 和 1 分别代表什么？调用方（Python）怎么用这个信息？

---

## 5.11 明日预告

Day 6 会写一个 60 行的 Python 界面，把这个 JSON 变成能点的窗口。
到那天，你的项目就有了"引擎 + 外壳"的完整形态。
