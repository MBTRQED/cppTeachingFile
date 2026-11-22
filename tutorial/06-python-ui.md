# Day 6：60 行 Python 界面（引擎 + 外壳）

**目标**：写一个最小的 Tkinter 窗口，读入 `out.json`，把语块显示出来。
不追求好看，只求**跑通链路**。

用时：约 2 小时。

---

## 6.0 今天做的事

昨天你的 C++ 已经能输出 JSON 了。今天加一个"外壳"：

```
chunkreader.exe --json a.txt > out.json
                ↓
        ui.py 读取 out.json
                ↓
          窗口显示语块
```

这一步走通，你就有了"引擎 + 外壳"的完整架构，报告里可以直接画这张图。

---

## 6.1 准备

1. 确认装了 Python：
   ```bat
   python --version
   ```
   没有就去 python.org 装，**安装时勾选 Add to PATH**。

2. 确认有 `out.json`：昨天用 `>` 重定向生成的那个。

3. 新建文件夹 `D:\cpp\ChunkReader\ui\`，把 `out.json` 放进去。

---

## 6.2 第一步：最小窗口（20 行）

新建 `ui\ui.py`：

```python
import tkinter as tk

root = tk.Tk()
root.title("语块阅读器")
root.geometry("900x600")

text = tk.Text(root, font=("Georgia", 18), wrap="word", padx=20, pady=20)
text.pack(fill="both", expand=True)

root.mainloop()
```

运行：

```bat
cd /d D:\cpp\ChunkReader\ui
python ui.py
```

应该看到一个空白窗口。**先让它出来，别急着堆功能。**

---

## 6.3 第二步：读 JSON 并显示（+20 行）

```python
import json
import tkinter as tk
from tkinter import filedialog

root = tk.Tk()
root.title("语块阅读器")
root.geometry("900x600")

text = tk.Text(root, font=("Georgia", 18), wrap="word", padx=20, pady=20)
text.pack(fill="both", expand=True)


def load():
    path = filedialog.askopenfilename(filetypes=[("JSON", "*.json")])
    if not path:
        return

    with open(path, encoding="utf-8") as f:
        data = json.load(f)

    text.delete("1.0", "end")
    for sent in data["sentences"]:
        for i, chunk in enumerate(sent["chunks"]):
            text.insert("end", chunk["text"])
            if i < len(sent["chunks"]) - 1:
                text.insert("end", "  |  ")
        text.insert("end", "\n\n")


btn = tk.Button(root, text="打开 JSON", command=load)
btn.pack(pady=8)

root.mainloop()
```

运行 → 点「打开 JSON」→ 选 `out.json` → 应该看到语块被 `|` 分开。

---

## 6.4 第三步：加高亮和计时（+40 行）

```python
import json
import time
import tkinter as tk
from tkinter import filedialog

root = tk.Tk()
root.title("语块阅读器")
root.geometry("900x620")

text = tk.Text(root, font=("Georgia", 18), wrap="word", padx=20, pady=20,
               state="disabled")
text.pack(fill="both", expand=True)

status = tk.Label(root, text="00:00.0", font=("Consolas", 20))
status.pack(pady=4)

start_time = None
running = False


def tick():
    if running:
        elapsed = time.time() - start_time
        status.config(text=f"{elapsed:05.1f}s")
        root.after(100, tick)


def toggle():
    global start_time, running
    if not running:
        start_time = time.time()
        running = True
        tick()
    else:
        running = False


def load():
    path = filedialog.askopenfilename(filetypes=[("JSON", "*.json")])
    if not path:
        return

    with open(path, encoding="utf-8") as f:
        data = json.load(f)

    text.config(state="normal")
    text.delete("1.0", "end")

    for sent in data["sentences"]:
        for i, chunk in enumerate(sent["chunks"]):
            tag = f"chunk_{id(chunk)}_{i}"
            text.insert("end", chunk["text"], tag)
            # 每个语块加淡淡的底色，一眼能看出切分
            text.tag_configure(tag, background="#eee9ff")
            if i < len(sent["chunks"]) - 1:
                text.insert("end", "  |  ")
        text.insert("end", "\n\n")

    text.config(state="disabled")


bar = tk.Frame(root)
bar.pack(pady=6)

tk.Button(bar, text="打开 JSON", command=load).pack(side="left", padx=6)
tk.Button(bar, text="开始/暂停", command=toggle).pack(side="left", padx=6)

root.mainloop()
```

现在你应该看到：**语块带浅紫色底 + 可计时**。

---

## 6.5 进阶（可选）：直接调 exe，不用手动生成 json

把"生成 out.json"这一步也自动化：

```python
import subprocess

def analyze(txt_path):
    exe = r"D:\cpp\ChunkReader\x64\Debug\ChunkReader.exe"
    result = subprocess.run(
        [exe, "--json", txt_path],
        capture_output=True, text=True, encoding="utf-8", timeout=10
    )
    if result.returncode != 0:
        raise RuntimeError(f"退出码 {result.returncode}\n{result.stderr}")
    return json.loads(result.stdout)
```

三个要点：

| 要点 | 说明 |
|---|---|
| 参数用**列表** | 不要用 `shell=True` 拼字符串，路径有空格会炸 |
| `encoding="utf-8"` | 否则中文乱码 |
| 检查 `returncode` | 非 0 就是失败，把 `stderr` 带进异常 |

---

## 6.6 常见错误

| 现象 | 原因 |
|---|---|
| `ModuleNotFoundError: tkinter` | Python 安装时没勾 tcl/tk，重装 |
| 窗口一闪而过 | 少了 `root.mainloop()` |
| 中文显示成方块 | 字体不支持，把 `Georgia` 换成 `Microsoft YaHei` |
| `json.decoder.JSONDecodeError` | out.json 里混了非 JSON 内容（比如调试输出） |
| 点了按钮没反应 | `command=load` 少写括号是对的；写了 `load()` 会在启动时执行一次 |

---

## 6.7 验收清单

- [ ] 窗口能打开
- [ ] 点「打开 JSON」能选文件并渲染
- [ ] 语块之间有分隔符，能一眼看出切分
- [ ] 计时按钮能开始/暂停
- [ ] 中文不乱码

---

## 6.8 架构图（报告里直接用）

```
┌──────────────┐   --json    ┌─────────────┐
│ chunkreader  │ ──────────> │  stdout     │
│   (C++)      │             │  JSON       │
└──────────────┘             └──────┬──────┘
                                    │ json.load
                             ┌──────▼──────┐
                             │   ui.py     │
                             │  (Python)   │
                             └─────────────┘
```

**这就是"引擎 + 外壳"**：C++ 负责算，Python 负责显示。换界面不用改引擎，
换引擎不用改界面。

---

## 6.9 明日预告

Day 7 不写新功能，做三件事：**入库、数行数、写复盘**。
这三件事看着无聊，但决定了你后面三周会不会乱。
