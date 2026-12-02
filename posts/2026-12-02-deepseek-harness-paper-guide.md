---
title: "2小时上手：用 DeepSeek Harness 辅导论文，从零部署全栈科研与双视频引擎完整教程"
date: 2026-12-02
---

# 2小时上手：用 DeepSeek Harness 辅导论文，从零部署全栈科研与双视频引擎完整教程

## 第一阶段：基础运行环境安装（Node.js、pnpm、Git）

以**管理员身份**打开 Windows PowerShell，按顺序执行以下配置。

### 1. 放行脚本与安装 Node.js 22 LTS

```powershell
# 1. 放行当前用户脚本执行策略（只需一次）
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# 2. 安装 Node.js 22 LTS（DSH 要求 ^22.19.0 或 >=24.0.0，切勿安装 v25）
winget install OpenJS.NodeJS.LTS -e --source winget --accept-package-agreements --accept-source-agreements
```

> 重要：安装完成后，关闭当前 PowerShell 窗口，重新打开一个新的管理员 PowerShell 使环境变量生效，然后执行验证：

```powershell
node -v   # 期望输出 v22.x
npm -v
```

### 2. 安装包管理器 pnpm

```powershell
npm install -g pnpm
pnpm -v
```

### 3. 安装与配置 Git（解决插件拉取与 GitHub 加速）

```powershell
# 1. 安装 Git
winget install Git.Git -e --source winget --accept-package-agreements --accept-source-agreements

# 2. 将 Git 加入系统 PATH 并立即生效
$gitPath = @("C:\Program Files\Git\cmd", "C:\Program Files\Git\bin")
$current = [Environment]::GetEnvironmentVariable("Path", "Machine")
foreach ($p in $gitPath) {
    if ($current -notlike "*$p*") {
        [Environment]::SetEnvironmentVariable("Path", "$current;$p", "Machine")
    }
}
$env:Path += ";C:\Program Files\Git\cmd;C:\Program Files\Git\bin"

# 3. 验证与全局初始化（请替换为你自己的名字和邮箱）
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
git config --global core.autocrlf true
git config --global init.defaultBranch main

# 4. 配置 GitHub 国内加速代理与 npm/pnpm 淘宝镜像源
git config --global url."https://ghfast.top/https://github.com/".insteadOf "https://github.com/"
npm config set registry https://registry.npmmirror.com
pnpm config set registry https://registry.npmmirror.com

# 验证配置
git config --get url."https://ghfast.top/https://github.com/".insteadOf
npm config get registry
```

## 第二阶段：安装与配置 Bun 运行时（插件前置依赖）

部分模型聚合插件（如 dsh-our-free-model）依赖 Bun 运行时。在管理员 PowerShell 中执行以下完整部署：

```powershell
# 1. 允许 Bun 执行安装脚本并全局安装
npm config set allow-scripts=bun --location=user
npm install -g bun --allow-scripts=bun

# 2. 定位 bun.exe 所在目录
$bunExe = Get-ChildItem "$env:APPDATA\npm\node_modules\bun" -Recurse -Filter "bun.exe" -ErrorAction SilentlyContinue | Select-Object -First 1 -ExpandProperty FullName
$bunDir = Split-Path $bunExe -Parent

# 3. 写入当前用户 PATH 并配置插件专用环境变量（必须指向 .exe）
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$bunDir*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$bunDir", "User")
}
$env:Path += ";$bunDir"
[Environment]::SetEnvironmentVariable("OUR_FREE_MODEL_BUN", $bunExe, "User")

# 4. 验证
Get-Command bun.exe
bun.exe --version
[Environment]::GetEnvironmentVariable("OUR_FREE_MODEL_BUN", "User")
```

## 第三阶段：DSH 桌面端注册与存储全迁 D 盘（关键防爆盘步骤）

在安装任何插件前，先注册自带 CLI 并将配置与依赖缓存全量迁往 D 盘，彻底避免 C 盘空间占满及后续升级报错。

### 1. 注册桌面端内置 `dsh` 命令

1. 安装并启动 **DeepSeek Harness** 桌面端（建议安装至 D:\deepseek harness）。
2. 点击顶部菜单栏 **应用** -> **管理 dsh 命令…**（英文版 Manage dsh Command…）-> 点击 **安装**。
3. **右键点击 Windows 右下角托盘中的 DSH 图标 -> 选择「退出」**（直接点窗口右上角 × 只是最小化到托盘，必须彻底退出）。

### 2. 验证进程清空与命令行来源

打开管理员 PowerShell，运行以下命令确认进程已完全关闭且 dsh 指向桌面版自带程序：

```powershell
# 1. 确认 DSH 进程已完全退出（必须无任何输出）
Get-Process | Where-Object { $_.ProcessName -like "*DeepSeek*" -or $_.ProcessName -like "*dsh*" }

# 2. 确认 dsh 路径结尾为 resources\runtime\cli\bin\dsh.cmd
(Get-Command dsh).Source
dsh --version
```

### 3. 将 DSH 数据目录与 npm/pnpm 缓存全量迁往 D 盘

```powershell
# 1. 建立 D 盘工作区与缓存目录
New-Item -ItemType Directory -Force -Path "D:\DeepSeek_WorkSpace", "D:\NodeCache\npm-cache", "D:\NodeCache\pnpm-store" | Out-Null

# 2. 重定向 npm 与 pnpm 缓存至 D 盘
npm config set cache "D:\NodeCache\npm-cache" --global
pnpm config set store-dir "D:\NodeCache\pnpm-store" --global

# 3. 无损迁移 C:\Users\<用户名>\.dsh 至 D 盘并建立目录联接（Junction）
$cDsh = "$env:USERPROFILE\.dsh"
$dDsh = "D:\DeepSeek_WorkSpace\.dsh"

if (Test-Path $cDsh) {
    $item = Get-Item $cDsh -Force
    if (-not ($item.Attributes -band [System.IO.FileAttributes]::ReparsePoint)) {
        robocopy $cDsh $dDsh /E /MOVE /R:2 /W:1
        Remove-Item $cDsh -Force -Recurse -ErrorAction SilentlyContinue
        cmd /c mklink /J "`"$cDsh`"" "`"$dDsh`""
    }
} else {
    New-Item -ItemType Directory -Force -Path $dDsh | Out-Null
    cmd /c mklink /J "`"$cDsh`"" "`"$dDsh`""
}
```

## 第四阶段：批量安装 DSH 核心插件栈与工作区设置

### 1. 命令行批量安装全部核心插件

保持 DSH 桌面端处于**退出状态**，在管理员 PowerShell 中一次性安装所有官方、社区与 GitHub 源码插件：

```powershell
$dsh = (Get-Command dsh).Source

$plugins = @(
    "dshmarket",
    "dsh-context",
    "billion-context",
    "@liustack/modlens",
    "dsh-genui",
    "@tt-ali/archify-dsh",
    "@vectorize-io/hindsight-coding-agents",
    "@weibaohui/skills-management",
    "@ebony-vinyl/dsh-our-free-model@latest",
    "github:WODE25500/dsh-token-diet"
)

foreach ($pkg in $plugins) {
    Write-Host "正在安装插件: $pkg ..." -ForegroundColor Cyan
    & $dsh plugin --profile desktop add $pkg
}

# 放行插件构建脚本并刷新虚拟存储链接
$profileDir = "D:\DeepSeek_WorkSpace\.dsh\profiles\desktop"
Push-Location $profileDir
pnpm install --fix-lockfile
Pop-Location
```

### 2. 启动 DSH 并切换默认工作区

1. 从开始菜单启动 **DeepSeek Harness**。
2. 点击左侧边栏 **工作区** 右侧的 **添加工作区图标（带加号的文件夹）**，选择 **`D:\DeepSeek_WorkSpace`**，使后续所有会话文件默认保存在 D 盘。

## 第五阶段：部署全套学术工具链（LaTeX、PlantUML、Graphviz、Pandoc、Python）

此阶段为系统级安装，安装后 DSH 与 Codex 均可直接调用。

### 1. 安装系统级编译与图表引擎

在管理员 PowerShell 中运行：

```powershell
# 1. 安装 MiKTeX (LaTeX)、OpenJDK 21、Graphviz、Pandoc
winget install MiKTeX.MiKTeX EclipseAdoptium.Temurin.21.JDK Graphviz.Graphviz JohnMacFarlane.Pandoc -e --source winget --accept-package-agreements --accept-source-agreements

# 2. 下载 PlantUML 核心 JAR 包至固定路径
New-Item -ItemType Directory -Force -Path "D:\WorkSpace\tools" | Out-Null
Invoke-WebRequest -Uri "https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar" -OutFile "D:\WorkSpace\tools\plantuml.jar"

# 3. 将 Graphviz 加入用户 PATH 并配置 PlantUML 环境变量
$gvBin = "C:\Program Files\Graphviz\bin"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$gvBin*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$gvBin", "User")
}
$env:Path += ";$gvBin"
[Environment]::SetEnvironmentVariable("PLANTUML_JAR", "D:\WorkSpace\tools\plantuml.jar", "User")

# 4. 安装 Python 科研绘图、Word 排版与网络请求库
python -m pip install --upgrade requests matplotlib seaborn numpy pandas scipy python-docx pillow
```

### 2. 全工具链连通性自检

```powershell
pdflatex --version | Select-Object -First 1
java -version
dot -V
pandoc --version | Select-Object -First 1
java -jar "D:\WorkSpace\tools\plantuml.jar" -testdot
python -c "import requests, matplotlib, seaborn, numpy, pandas, scipy, docx, PIL; print('All Python Academic & Video Libs OK')"
```

> 验证标准：plantuml.jar -testdot 必须输出 Installation seems OK. File generation OK。

## 第六阶段：配置双视频引擎（Seedance + 可灵）与硬熔断原生 Skill

通过固化本地确定性 CLI 脚本与标准 SKILL.md，确保 DSH 严格执行学术输出标准与 HTTP 402 余额不足代码级硬熔断。

### 1. 写入视频引擎密钥与建立目录

在 PowerShell 中替换你的真实密钥并运行：

```powershell
$sidruneKey = "sk-替换为你的Sidrune真实密钥"
$klingKey   = "替换为你的可灵真实密钥"

New-Item -ItemType Directory -Force -Path "D:\DeepSeek_WorkSpace\tools", "D:\DeepSeek_WorkSpace\Media_Outputs", "D:\DeepSeek_WorkSpace\.dsh\skills\academic-and-video-suite" | Out-Null

[Environment]::SetEnvironmentVariable("SIDRUNE_VIDEO_KEY", $sidruneKey, "User")
[Environment]::SetEnvironmentVariable("KLING_API_KEY", $klingKey, "User")
```

### 2. 创建双视频硬熔断脚本 `video_engine.py`

在 PowerShell 中运行 notepad "D:\DeepSeek_WorkSpace\tools\video_engine.py"，粘贴以下内容并保存：

```python
import argparse
import json
import os
import sys
import time
from pathlib import Path
import requests

MEDIA_DIR = Path(r"D:\DeepSeek_WorkSpace\Media_Outputs")
MEDIA_DIR.mkdir(parents=True, exist_ok=True)


def abort_insufficient_balance(engine: str, detail: str):
    print(f"\n[FATAL_INSUFFICIENT_BALANCE] 引擎 [{engine}] 余额不足或资源包已耗尽！", file=sys.stderr)
    print(f"详细返回: {detail}", file=sys.stderr)
    print("根据硬熔断规则：已立即中止任务，严禁自动切换至另一个引擎扣费。请向用户汇报并等待指令。", file=sys.stderr)
    sys.exit(2)


def check_quota_error(engine: str, status_code: int, text: str):
    lower = text.lower()
    keywords = ("insufficient_quota", "insufficient balance", "quota", "余额不足", "欠费", "资源包", "expired")
    if status_code in (402, 403) or any(k in lower for k in keywords):
        abort_insufficient_balance(engine, f"HTTP {status_code} - {text[:300]}")


def run_seedance(prompt: str, model: str, out_name: str):
    api_key = os.getenv("SIDRUNE_VIDEO_KEY", "").strip()
    if not api_key:
        print("[ERROR] 未检测到环境变量 SIDRUNE_VIDEO_KEY", file=sys.stderr)
        sys.exit(1)

    url = "https://cn.sidrune.ai/v1/videos/generations"
    headers = {"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"}
    payload = {"model": model, "prompt": prompt}

    resp = requests.post(url, headers=headers, json=payload, timeout=60)
    check_quota_error("Seedance (Sidrune)", resp.status_code, resp.text)
    if resp.status_code >= 400:
        print(f"[ERROR] Seedance 请求失败 HTTP {resp.status_code}: {resp.text}", file=sys.stderr)
        sys.exit(1)

    data = resp.json()
    out_file = MEDIA_DIR / out_name
    out_file.with_suffix(".json").write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"[OK] Seedance 任务已提交，响应记录保存至: {out_file.with_suffix('.json')}")
    print(json.dumps(data, ensure_ascii=False))


def run_kling(prompt: str, out_name: str):
    api_key = os.getenv("KLING_API_KEY", "").strip()
    if not api_key:
        print("[ERROR] 未检测到环境变量 KLING_API_KEY", file=sys.stderr)
        sys.exit(1)

    url = "https://api.klingai.com/v1/videos/text2video"
    headers = {"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"}
    payload = {"model_name": "kling-v1-6", "prompt": prompt}

    resp = requests.post(url, headers=headers, json=payload, timeout=60)
    check_quota_error("可灵 (Kling)", resp.status_code, resp.text)
    if resp.status_code >= 400:
        print(f"[ERROR] 可灵请求失败 HTTP {resp.status_code}: {resp.text}", file=sys.stderr)
        sys.exit(1)

    data = resp.json()
    out_file = MEDIA_DIR / out_name
    out_file.with_suffix(".json").write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"[OK] 可灵任务已提交，响应记录保存至: {out_file.with_suffix('.json')}")
    print(json.dumps(data, ensure_ascii=False))


def main():
    parser = argparse.ArgumentParser(description="双视频引擎硬熔断调用器")
    parser.add_argument("--engine", choices=["seedance", "kling"], default="seedance")
    parser.add_argument("--model", default="doubao-seedance-2-5-260628")
    parser.add_argument("--prompt", required=True)
    parser.add_argument("--out", default=f"video_{int(time.time())}.mp4")
    args = parser.parse_args()

    if args.engine == "seedance":
        run_seedance(args.prompt, args.model, args.out)
    else:
        run_kling(args.prompt, args.out)


if __name__ == "__main__":
    main()
```

### 3. 创建 UML 高清渲染脚本 `uml_render.py`

在 PowerShell 中运行 notepad "D:\DeepSeek_WorkSpace\tools\uml_render.py"，粘贴以下内容并保存：

```python
import argparse
import os
import subprocess
import sys
from pathlib import Path

PLANTUML_JAR = Path(os.getenv("PLANTUML_JAR", r"D:\WorkSpace\tools\plantuml.jar"))


def render_puml(src_path: Path, out_dir: Path):
    if not PLANTUML_JAR.exists():
        print(f"[ERROR] 找不到 {PLANTUML_JAR}", file=sys.stderr)
        sys.exit(1)
    out_dir.mkdir(parents=True, exist_ok=True)
    cmd = [
        "java",
        "-DPLANTUML_LIMIT_SIZE=8192",
        "-jar",
        str(PLANTUML_JAR),
        "-tpng",
        "-charset",
        "UTF-8",
        "-o",
        str(out_dir.resolve()),
        str(src_path.resolve()),
    ]
    subprocess.run(cmd, check=True)
    png_file = out_dir / f"{src_path.stem}.png"
    print(f"[OK] PlantUML 高清渲染完成: {png_file}")


def render_dot(src_path: Path, out_dir: Path):
    out_dir.mkdir(parents=True, exist_ok=True)
    png_file = out_dir / f"{src_path.stem}.png"
    cmd = ["dot", "-Tpng", "-Gdpi=300", str(src_path.resolve()), "-o", str(png_file.resolve())]
    subprocess.run(cmd, check=True)
    print(f"[OK] Graphviz 300DPI 渲染完成: {png_file}")


def main():
    parser = argparse.ArgumentParser(description="可提交级 UML 高清渲染工具")
    parser.add_argument("--src", required=True, help=".puml 或 .dot 源码路径")
    parser.add_argument("--outdir", default=r"D:\DeepSeek_WorkSpace\Media_Outputs")
    args = parser.parse_args()

    src = Path(args.src)
    out = Path(args.outdir)
    if src.suffix.lower() in (".puml", ".plantuml", ".iuml"):
        render_puml(src, out)
    elif src.suffix.lower() in (".dot", ".gv"):
        render_dot(src, out)
    else:
        print("[ERROR] 仅支持 .puml 或 .dot/.gv 源码文件", file=sys.stderr)
        sys.exit(1)


if __name__ == "__main__":
    main()
```

### 4. 创建 DSH 原生技能文件 `SKILL.md`

在 PowerShell 中运行 notepad "D:\DeepSeek_WorkSpace\.dsh\skills\academic-and-video-suite\SKILL.md"，粘贴以下内容并保存：

````markdown
---
name: academic-and-video-suite
description: 全套学术论文 Word (.docx) 交付、可提交级 UML 渲染、Python 严谨学术绘图，以及 Seedance/可灵双视频引擎硬熔断调用规范。
---

# 学术交付、严谨绘图与双视频引擎硬规范

## 1. 学术论文与 Word (.docx) 交付
- 撰写完整学术论文时，必须输出可直接编辑与提交的 Word（`.docx`）文档（使用 Python `python-docx` 或 `pandoc` 生成规范标题、摘要、章节编号、三线表与参考文献），同时保留可追溯的源码。

## 2. 可提交级 UML 流程图（禁止纯文本凑合）
- 绘制 UML 图（时序图、类图、活动图、用例图、组件图）时，必须先编写 `.puml` 或 `.dot` 源码，随后调用确定性渲染脚本生成高清 PNG 后再插入 Word 文档：
  `python D:\DeepSeek_WorkSpace\tools\uml_render.py --src "<源码路径>" --outdir "D:\DeepSeek_WorkSpace\Media_Outputs"`

## 3. 严谨学术图表红线（严禁生图模型瞎画）
- 统计图、折线图、热力图、实验对比图与数学函数图像，必须使用 Python（`matplotlib` / `seaborn` / `pandas`）或 LaTeX（`TikZ` / `PGFPlots`）生成 >= 300 DPI 图像，严禁调用任何图像生成模型绘制带数据或文字标签的图表。

## 4. 写实与创意视频双引擎（硬熔断机制）
- 生成视频时，**必须**通过本地确定性 CLI 工具调用（严禁自行手写绕过校验的请求）：
  - 日常概念演示 / 默认优先（Sidrune 中转站 `doubao-seedance-2-5-260628`）：`python D:\DeepSeek_WorkSpace\tools\video_engine.py --engine seedance --prompt "<视频提示词>"`
  - 电影光影空镜 / 明确指定可灵：`python D:\DeepSeek_WorkSpace\tools\video_engine.py --engine kling --prompt "<视频提示词>"`
- **欠费立即硬熔断**：若脚本返回退出码 `2` 或输出 `[FATAL_INSUFFICIENT_BALANCE]`（HTTP 402 / 余额不足 / 资源包耗尽），**必须立即中止当前任务，严禁擅自切换到另一个引擎继续扣费**，立刻向用户汇报具体是哪个引擎欠费并等待指示。
````

## 第七阶段：最终重启与四大核心场景标准用法

### 1. 托盘重启与对话界面设置

1. **托盘重启 DSH**：右键点击系统托盘中的 **DeepSeek Harness** 图标 -> **退出** -> 从开始菜单重新启动，使其读取全部新增环境变量与本地技能。
2. **界面状态检查**：
    - 确认输入框上方工作区已切换为 **`DeepSeek_WorkSpace`**（非 C 盘默认工作区）。
    - 确认输入框上方模式处于常规助手模式（不要停留在专门用于新建预设的「创造模式」）。
    - 点击输入框下方的 **「技能」** 选择 **`academic-and-video-suite`**（或直接在输入框开头输入 /academic-and-video-suite  加上具体任务，注意只保留一遍指令前缀）。

### 2. 四大核心场景的标准用法示例

### 场景 1：写完整学术论文 + 输出可提交 Word（`.docx`）

- **输入示例**：/academic-and-video-suite 请围绕“基于多模态大模型的学术图表自动校验方法”撰写一篇完整的学术论文，包含摘要、引言、相关工作、方法架构、实验分析与参考文献，并生成规范排版的 Word 文档保存到 D:\DeepSeek_WorkSpace\paper.docx。
- **实际执行效果**：自动调用本地 Python 的 python-docx（或 pandoc），把标题层级、三线表、公式和引用全部排好版，直接输出 .docx 文件和对应源码。

### 场景 2：绘制高清 UML 图（自动调用 `plantuml.jar` 与 `dot`）

- **输入示例**：/academic-and-video-suite 请为上述论文的系统架构画一张详细的 UML 类图和一张时序图，用 PlantUML 编写源码并渲染为高清 PNG 图片，同时插入到 paper.docx 的第三章中。
- **实际执行效果**：在本地生成 .puml 源码，强制调用 D:\DeepSeek_WorkSpace\tools\uml_render.py 驱动 plantuml.jar 和 Graphviz 输出高分辨率 PNG 图，再嵌入 Word 文档，不会用纯文本字符画凑数。

### 场景 3：生成严谨科研统计图（自动调用 Python 绘图库）

- **输入示例**：/academic-and-video-suite 请用 Python 的 matplotlib 和 seaborn 绘制一张三组模型在不同数据集上的准确率与推理耗时对比双轴柱状折线图（300 DPI），保存到 D:\DeepSeek_WorkSpace\Media_Outputs\exp_compare.png。
- **实际执行效果**：编写精确的 Python 数据绘图脚本出图，严格遵守“不调用生图模型画数据图表”的红线。

### 场景 4：调用 Seedance / 可灵双视频引擎（带代码级欠费硬熔断）

- **默认调用 Seedance（Sidrune 中转站 `doubao-seedance-2-5-260628`）**：/academic-and-video-suite 生成一段 5 秒的写实风格概念演示视频：清晨阳光洒在现代科研实验室的玻璃桌面上，全息三维数据模型缓缓旋转。
- **指定调用可灵（Kling）**：/academic-and-video-suite 使用可灵引擎生成一段电影级光影空镜：雨夜的东京街头，霓虹灯倒映在湿润的柏油路面上，镜头缓缓推进。
- **硬熔断保护机制**：一旦调用的引擎返回 HTTP 402 或余额不足，video_engine.py 会直接抛出 [FATAL_INSUFFICIENT_BALANCE] 并以退出码 2 终止进程，DSH 会立刻停下来向你汇报具体哪家欠费，绝不会擅自切到另一家扣费。
