# Day 7：复盘、入库、数行数（第一周收尾）

**目标**：不写新功能。把代码管起来、把进度量化、把问题记下来。
今天做完，第一周的里程碑就算达成了。

用时：约 2 小时。

---

## 7.0 第一周你应该已经有的东西

| 项 | 在哪 |
|---|---|
| 能编译运行的 VS 项目 | `D:\cpp\ChunkReader\` |
| 分词函数 | `text.h` / `text.cpp` |
| JSON 输出 | `chunkreader --json xxx.txt` |
| 一个 Python 窗口 | `ui\ui.py` |
| 能打开样例文件 | `data\sample.txt` |

如果缺哪一项，今天先补齐，别往下走。

---

## 7.1 第一步：装 Git（10 分钟）

```bat
git --version
```

- 有版本号 → 跳过
- 没有 → 装 [git-scm.com](https://git-scm.com/download/win)，一路默认

VS 安装时一般会带 Git，先检查。

---

## 7.2 第二步：初始化仓库（10 分钟）

```bat
cd /d D:\cpp\ChunkReader
git init
```

### 先写 `.gitignore`

在项目根目录新建 `.gitignore`（注意开头有个点）：

```
# 编译产物
x64/
Debug/
Release/
*.exe
*.obj
*.pdb
*.ilk
*.idb

# VS 本地配置
.vs/
*.user
*.suo

# Python
__pycache__/
*.pyc

# 临时
out.json
```

**不加 `.gitignore` 的后果**：`x64/Debug` 里几百 MB 的中间文件全进仓库，
以后 push 会卡死，diff 也没法看。

### 提交

```bat
git add .
git commit -m "Day1-7: 项目骨架 + 分词 + JSON + Python 界面"
```

验证：

```bat
git log --oneline
```

应该看到一条记录。

---

## 7.3 第三步：数行数（10 分钟）

老师要求"自写 C++ 超过 1500 行"，你得随时知道自己到哪了。

### 方法 A：VS 自带的代码度量

> 菜单「分析」→「计算代码度量值」

会给每个文件的：行数、类数、方法数、圈复杂度。

### 方法 B：PowerShell 一行命令

```powershell
Get-ChildItem -Recurse -Include *.cpp,*.h |
  Where-Object { $_.FullName -notmatch '\\x64\\|\\Debug\\|\\.vs\\' } |
  ForEach-Object { "{0,-30} {1,6}" -f $_.Name, (Get-Content $_ | Measure-Object -Line).Lines }
```

最后加总：

```powershell
(Get-ChildItem -Recurse -Include *.cpp,*.h |
  Where-Object { $_.FullName -notmatch '\\x64\\|\\Debug\\|\\.vs\\' } |
  Get-Content | Measure-Object -Line).Lines
```

### 方法 C：cloc（最专业）

去 [github.com/AlDanial/cloc](https://github.com/AlDanial/cloc) 下载 `cloc.exe`，
放到 PATH 里，然后：

```bat
cloc --include-lang=C++ .
```

它会自动排除空行和注释，给你"代码行数"。

**注意**：老师说的"1500 行"通常指**代码行**（不含空行注释）。
用 cloc 统计最稳，报告里截图它也最有说服力。

---

## 7.4 第四步：代码自检（30 分钟）

按这张表过一遍，每项都要能回答"是"：

| 检查项 | 怎么查 |
|---|---|
| 没有硬编码路径 | 搜索 `D:\`、`C:\` |
| 每个函数不超过 50 行 | 看最长的那个 |
| 变量名有意义 | 没有 `a`、`b`、`tmp1` |
| 没有魔法数字 | 9、140 这类数字有常量名 |
| 错误都处理了 | 文件打不开、参数缺失 |
| 没有 `cout` 调试残留 | 搜索 `cout <<` 看是否该留 |
| 头文件没有 `using namespace std` | 打开 `.h` 检查 |

**发现的问题记下来，别今天全改**——留到 Day 18 统一整理。

---

## 7.5 第五步：写周复盘（20 分钟）

新建 `docs\week1.md`：

```markdown
# 第一周复盘

## 完成了什么
- 环境：VS Community + C++ 工作负载
- Day 2：读文件、统计行数/字符数/词数
- Day 3：分词（Token 结构体 + 状态机）
- Day 4：拆成 text.h / text.cpp
- Day 5：JSON 输出
- Day 6：Python 界面跑通

## 踩过的坑
1. `int main{` 少了括号，报错却指向下一行
2. 单词计数放在 while 外面，只统计了最后一行
3. data 文件夹没建，相对路径打不开文件
4. 文件被写成 UTF-8 BOM，导致第一个词匹配失败

## 当前代码量
- C++：xxx 行
- Python：xxx 行

## 下周要做的
- Day 8：打分器（规则）
- Day 9-10：DP 解码
- Day 11：切块编排
- Day 12：接进 JSON
- Day 13：词典与词性
```

**这份复盘最后可以直接变成报告的"开发过程"章节**，别扔。

---

## 7.6 第六步：打个标签（5 分钟）

```bat
git tag v0.1-week1
```

以后如果改崩了，可以回到这个点：

```bat
git checkout v0.1-week1
```

---

## 7.7 验收清单

- [ ] `git log --oneline` 至少一条提交
- [ ] `.gitignore` 生效（`git status` 里看不到 `x64/`）
- [ ] 知道自己的 C++ 行数（记在复盘里）
- [ ] `docs/week1.md` 写完
- [ ] 打了 tag `v0.1-week1`

---

## 7.8 第一周里程碑（对照检查）

| 里程碑 | 标准 | 达成？ |
|---|---|---|
| M1 | 能对任意句子输出 token 序列 | |
| M1.5 | 能输出合法 JSON | |
| M2 | Python 能显示这些语块 | |
| M3 | 代码有版本管理 | |

**四项全勾，第一周才算过。** 有一项没勾，第二周开始前补上——
第二周要写 DP，那是最难的部分，地基不稳会塌。

---

## 7.9 下周预告

Day 8 开始进入核心算法：

```
Day 8   打分器：给每个空隙算一个分数
Day 9   DP 入门：纸上手推
Day 10  DP 实现：代码复现手推结果
Day 11  切块编排：把分数变成语块
Day 12  接进 JSON：界面看到真实切分
```

**Day 8 的打分器只是"规则加权"**，不难；Day 9-10 的 DP 才是分水岭。
到时候我会把纸上推导的过程一步步写出来。
