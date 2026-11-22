# Day 4：把分词拆进 `text.cpp`（第一次多文件工程）

**目标**：把昨天挤在 `main.cpp` 里的 `Token` 和 `tokenize` 拆成独立文件，
理解「声明 / 定义 / 编译单元」这三个词到底什么意思。

用时：约 2 小时。

---

## 4.0 先看现状

你现在（Day 3 结束）的文件大概长这样：

```cpp
// main.cpp —— 120 行左右
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <cctype>

using namespace std;

struct Token { ... };              // ← 应该搬走
vector<Token> tokenize(...) { ... } // ← 应该搬走

int main() {
    // 读文件、统计、调 tokenize、打印
}
```

问题：`main` 是"入口"，不该同时兼任"工具库"。

---

## 4.1 为什么要拆（先想清楚再动手）

| 理由 | 说明 |
|---|---|
| 文件会越来越长 | 后面还有 chunk、timer、report，全塞 main 会到 800 行 |
| 要复用 | `chunk.cpp` 也要用 `Token`，不能复制一份结构体 |
| 能单独测试 | 拆出去后可以写一个只测 `tokenize` 的小程序 |
| 老师会看结构 | 多文件 + 头文件是"工程能力"的直接证据 |

---

## 4.2 三个概念（今天最重要的一段）

| 概念 | 含义 | 类比 |
|---|---|---|
| **声明** | 告诉编译器"存在这个东西"，**不写实现** | 餐厅的菜单 |
| **定义** | 真正的实现，**只能有一份** | 厨房里真的把菜做出来 |
| **编译单元** | 每个 `.cpp` 单独编译成一个 `.obj` | 每个厨师各做各的 |
| **链接** | 把所有 `.obj` 拼成一个 `.exe` | 最后摆盘上桌 |

规则：

- 头文件（`.h`）放**声明**：结构体、函数原型、常量
- 源文件（`.cpp`）放**定义**：函数体
- `main.cpp` 只 `#include` 头文件，不关心实现放在哪

---

## 4.3 第一步：新建 `text.h`

在「头文件」筛选器上右键 → 添加 → 新建项 → **头文件(.h)** → 命名 `text.h`

```cpp
#pragma once

#include <string>
#include <vector>

struct Token {
    std::string text;     // 片段原文
    size_t pos;           // 在原句中的起始位置
    bool isPunct;         // 是否标点
};

// 把一行文本切成 token
std::vector<Token> tokenize(const std::string& line);
```

两个细节：

1. **`#pragma once`**：保证这个头文件被 include 多次也只展开一次（等价于传统的 include guard）
2. **这里不写 `using namespace std;`**：头文件会被别人 include，在里面打开命名空间会污染整个项目。所以写全 `std::`

---

## 4.4 第二步：新建 `text.cpp`

「源文件」右键 → 添加 → 新建项 → **C++ 文件(.cpp)** → 命名 `text.cpp`

```cpp
#include "text.h"

#include <cctype>

std::vector<Token> tokenize(const std::string& line) {
    std::vector<Token> out;
    std::string buf;
    size_t start = 0;

    for (size_t i = 0; i < line.size(); ) {
        unsigned char c = static_cast<unsigned char>(line[i]);

        if (c >= 0x80) { ++i; continue; }          // 中文暂不处理

        if (std::isspace(c)) {
            if (!buf.empty()) { out.push_back({buf, start, false}); buf.clear(); }
            ++i;
            continue;
        }

        if (std::isalnum(c)) {
            if (buf.empty()) start = i;
            buf += line[i];
            ++i;
            continue;
        }

        if (c == '\'' || c == '-') {
            bool nextIsLetter = (i + 1 < line.size()) &&
                                std::isalpha(static_cast<unsigned char>(line[i + 1]));
            if (!buf.empty() && nextIsLetter) { buf += line[i]; ++i; continue; }
        }

        if (!buf.empty()) { out.push_back({buf, start, false}); buf.clear(); }
        out.push_back({std::string(1, line[i]), i, true});
        ++i;
    }

    if (!buf.empty()) out.push_back({buf, start, false});
    return out;
}
```

> 这就是你 Day 3 写的函数，只是把 `using namespace std` 换成了 `std::`，
> 并且参数名从 `s` 改成 `line`。

---

## 4.5 第三步：改 `main.cpp`

删掉 `struct Token` 和整个 `tokenize` 函数，只留：

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <vector>

#include "text.h"      // ← 只声明在这里

using namespace std;

int main() {
    // 原来的读文件逻辑不变
    // 调用 tokenize(line) 也不变
}
```

**注意**：`main.cpp` 里不要 `#include "text.cpp"`。这是新手最常见的错误——
include 源文件会把实现复制进来，导致"重复定义"。

---

## 4.6 第四步：把 `text.cpp` 加进项目（关键）

拆文件后如果出现：

```
LNK2019  无法解析的外部符号 "class std::vector<...> __cdecl tokenize(...)"
```

**99% 是因为 `text.cpp` 没有被加入项目**，编译器根本没编译它。

解决方法：

> 右键「源文件」→ **添加 → 现有项** → 选中 `text.cpp` → 添加

验证：解决方案资源管理器里，「源文件」下面应该同时有 `main.cpp` 和 `text.cpp`。

---

## 4.7 编译运行

预期：**行为完全不变**，输出和 Day 3 一模一样。

如果行为变了，说明搬运时改了逻辑——用 `git diff` 或对比代码检查。

---

## 4.8 常见错误对照表

| 报错 | 原因 | 解决 |
|---|---|---|
| `LNK2019` 无法解析的外部符号 `tokenize` | `text.cpp` 没进项目 | 添加到「源文件」 |
| `LNK2005` 已经在 main.obj 中定义 | 把头文件写成了实现，或 include 了 `.cpp` | 头文件只放声明 |
| `C2065` `Token` 未定义 | 忘了 `#include "text.h"` | 加 include |
| `C2011` `Token` 重定义 | 头文件没有 `#pragma once` | 加上 |
| `C1010` 预编译头意外结束 | VS 项目默认要求 `pch.h` | 项目属性 → C/C++ → 预编译头 → 选"不使用" |

---

## 4.9 验收清单

- [ ] 有三个文件：`main.cpp`、`text.h`、`text.cpp`
- [ ] 「源文件」筛选器里能看到 `main.cpp` 和 `text.cpp`
- [ ] 编译 0 错误 0 警告
- [ ] 输出与 Day 3 完全一致
- [ ] 提交一次：`git commit -m "Day4: 拆分 text.h/text.cpp"`

---

## 4.10 思考题（明天会用到）

1. 如果两个 `.cpp` 都 `#include "text.h"`，`struct Token` 会被定义两次吗？
   —— 不会。头文件展开两次，但结构体定义在同一个编译单元里只允许一次；
   不同编译单元各自有一份**类型信息**，链接时不会冲突。函数**定义**才会冲突。
2. 为什么函数**声明**可以出现在多个文件里，**定义**不行？
3. 如果把 `tokenize` 改成 `inline` 并写进头文件，会发生什么？

---

## 4.11 今天的产出

```
main.cpp      ~70 行（只剩流程）
text.h        ~15 行（声明）
text.cpp      ~55 行（实现）
```

看起来代码总量没变，但**结构从"一个大文件"变成了"可扩展的工程"**。
接下来 Day 5 加 JSON、Day 6 加界面，都往这个骨架上挂。
