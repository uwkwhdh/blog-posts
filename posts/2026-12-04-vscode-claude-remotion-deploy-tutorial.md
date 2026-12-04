---
title: "全新 Windows 电脑：VS Code + Claude Code + /video Remotion 全栈部署与科研工作站配置手册"
date: 2026-12-04
---

# 全新 Windows 电脑：VS Code + Claude Code + /video Remotion 全栈部署与科研工作站配置手册

> VS Code 版 Claude Code · 中转站接入 · 模块化 Skill 架构（/academic-suite + /video Remotion）· D:\Claude_WorkSpace 无损联接防爆盘 · 懒人 GitHub 发布

## 第一阶段：基础环境准备与 GitHub 镜像加速

### 1. 网络代理与节点验证（如需访问海外官方资源）

网络说明：若使用 Clash Verge Rev v2.5.10 及以上版本开启虚拟网卡（TUN 模式），新版已取消独立服务安装项，右键点击 Clash Verge 图标选择「以管理员身份运行」即可直接开启虚拟网卡接管全机流量（确保 PowerShell 终端中的 git / npx 也可走代理）。配置好第三方中转站后，日常调用 Claude 接口无需开启全局代理，直连即可获得最低延迟。

### 2. 在管理员 PowerShell 终端中一键安装 Node.js 22 LTS、Git 与 pnpm，并配置国内镜像与 GitHub 加速

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
winget install OpenJS.NodeJS.LTS -e --source winget --accept-package-agreements --accept-source-agreements
winget install Git.Git -e --source winget --accept-package-agreements --accept-source-agreements
$env:Path += ";C:\Program Files\nodejs;C:\Program Files\Git\cmd;C:\Program Files\Git\bin"
npm install -g pnpm
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
git config --global core.autocrlf true
git config --global init.defaultBranch main
git config --global url."https://ghfast.top/https://github.com/".insteadOf "https://github.com/"
npm config set registry https://registry.npmmirror.com
pnpm config set registry https://registry.npmmirror.com
# 可选：验证当前终端出口 IP
curl.exe -s https://ipinfo.io/json
```

## 第二阶段：安装 VS Code 与 VS Code 版 Claude Code

中转站选型提示：前期可使用 Sidrune（https://cn.sidrune.ai）中转站，后续大用量可切换至 ModelFlare（套餐购买详情见 GitHub stars）。注意在中转站后台将 API 密钥分组切换为官方/高稳定倍率通道（避免使用易断流的低倍率逆向通道）。

### 步骤 1（安装 VS Code 与扩展）

下载并安装 Visual Studio Code，打开左侧「扩展」面板（Ctrl + Shift + X），搜索并安装官方扩展「Claude Code for VS Code」。

### 步骤 2（填写中转站网关参数）

进入 VS Code 设置（Ctrl + ,）或 Claude Code 扩展配置页，填写中转站网关地址（如 https://cn.sidrune.ai）与完整 API 密钥（sk-...），务必核对仅粘贴一遍，避免重复粘贴导致 401 鉴权失败。

### 步骤 3（应用并重载验证）

保存配置后在 VS Code 中执行 Developer: Reload Window 重载窗口，打开 Claude Code 面板发送测试消息确认连接正常；日常变更网关域名、模型分组或密钥直接在 VS Code 设置中修改即可。

## 第三阶段：D:\Claude_WorkSpace 无损联接与模块化 Skill 一键部署（防 C 盘爆盘）

设计思路：将通用规则与专项能力彻底解耦——全局 CLAUDE.md 只保留语言与存储红线（不拖累日常开发），把知网论文/学术 PPT/UML/300 DPI 图表规范完整封装进 /academic-suite，把本地 Remotion 视频工作流与第六条规范封装进 /video，并安装精选高频外部 Skill。

先关闭正在运行的 VS Code / Claude Code 会话，以「管理员身份」打开 Windows PowerShell（开启 Clash TUN 模式），执行以下全自动部署脚本：

```powershell
# 1. 创建 D 盘 Claude 专属目录结构与 Node 全局缓存目录
New-Item -ItemType Directory -Force -Path `
    "D:\Claude_WorkSpace\.claude\skills\academic-suite", `
    "D:\Claude_WorkSpace\.claude\skills\video", `
    "D:\Claude_WorkSpace\Projects", `
    "D:\Claude_WorkSpace\Media_Outputs", `
    "D:\Claude_WorkSpace\tools", `
    "D:\Claude_WorkSpace\video\remotion_studio\src", `
    "D:\NodeCache\npm-cache", `
    "D:\NodeCache\pnpm-store" | Out-Null

npm config set cache "D:\NodeCache\npm-cache" --global
pnpm config set store-dir "D:\NodeCache\pnpm-store" --global

# 2. 无损迁移 ~/.claude 目录至 D:\Claude_WorkSpace\.claude 并建立 Junction 联接
$src = Join-Path $env:USERPROFILE ".claude"
$dst = "D:\Claude_WorkSpace\.claude"
if (Test-Path $src) {
    $item = Get-Item $src -Force
    if (-not ($item.Attributes -band [System.IO.FileAttributes]::ReparsePoint)) {
        robocopy $src $dst /E /MOVE /R:2 /W:1 | Out-Null
        Remove-Item $src -Force -Recurse -ErrorAction SilentlyContinue
        cmd /c mklink /J "`"$src`"" "`"$dst`"" | Out-Null
    }
} else {
    cmd /c mklink /J "`"$src`"" "`"$dst`"" | Out-Null
}

# 3. 安装精选外部 Skill（find-skills / agent-browser / grill-me / grill-with-docs / design-mobile-apps）及 Remotion 官方子技能包
npx -y skills add vercel-labs/skills --skill find-skills -g --agent claude-code -y
npx -y skills add vercel-labs/agent-browser --skill agent-browser -g --agent claude-code -y
npx -y skills add mattpocock/skills --skill grill-me -g --agent claude-code -y
npx -y skills add mattpocock/skills --skill grill-with-docs -g --agent claude-code -y
npx -y skills add designed-by-ai/skills --skill design-mobile-apps -g --agent claude-code -y
npx -y skills add remotion-dev/skills -g --agent claude-code -y
npx -y agent-browser install

# 4. 封装 /academic-suite 技能（完整无删减包装第 2~5 条学术论文、PPT、UML 与 300 DPI 图表规范）
$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
$academicSkill = @'
---
name: academic-suite
description: 知网中文计算机学术论文（.docx）、学术汇报/答辩 PPT（.pptx / Beamer）、PlantUML/Graphviz 高清 UML 架构图与 300 DPI 科研统计图表全链路交付规范。
argument-hint: "[论文撰写、学术PPT制作、UML架构图或实验统计图表任务]"
---

# 知网级学术交付与科研图表硬规范

用户科研交付任务：$ARGUMENTS

请严格按以下 4 项硬标准执行，任何细节不得省略或降级：

1. **知网中文计算机学术论文规范（.docx 交付）**：
   - 撰写完整论文时，必须编写并运行 Python 脚本（调用 `python-docx`）生成可直接提交的 Word（.docx）文档，保留可追溯源码。
   - 排版硬标准：包含中英文标题、摘要与关键词、三级章节编号（`1` / `1.1` / `1.1.1`）；正文中文宋体小四、英文与数字 Times New Roman、1.25倍行距；表格必须使用学术三线表（仅保留顶线、栏目线、底线，去掉所有竖线）；图题置于图下方、表题置于表上方并自动编号；数学公式使用 LaTeX 语法或规范公式排版并右对齐编号；文末附符合 GB/T 7714 标准的顺序编码制参考文献。

2. **学术 PPT 交付规范（.pptx / Beamer）**：
   - 生成学术汇报或答辩 PPT 时，默认编写 Python 脚本（调用 `python-pptx` 或 `pptxgenjs`）生成 16:9 宽屏 `.pptx` 文件（若用户指定 LaTeX 则调用 MiKTeX 的 `xelatex`/`pdflatex` 编译 Beamer PDF）。
   - 结构标准：包含封面、研究背景与痛点、核心方法架构（必须嵌入渲染后的 UML 架构图）、实验设计与对比分析（必须嵌入 300 DPI 统计图）、结论与展望；每页要点精炼，严禁大段纯文本复制粘贴。

3. **可提交级 UML 流程图规范**：
   - 绘制系统架构图、时序图、类图、活动图时，必须先写规范 `.puml` 或 `.dot` 源码，随后调用确定性脚本渲染高清 PNG 再插入论文或 PPT：
     `python D:\Claude_WorkSpace\tools\uml_render.py --src "<源码路径>" --outdir "D:\Claude_WorkSpace\Media_Outputs"`
   - 严禁使用 ASCII 字符框或纯文本凑合。

4. **严谨图表红线（严禁生图模型瞎画）**：
   - 统计图、折线图、热力图、实验对比图与函数图像，必须编写 Python 脚本（`matplotlib` / `seaborn` / `pandas`，配置中文字体防方框乱码，导出 `dpi=300` PNG），严禁调用任何生图模型绘制带数据或文字标签的图表。
'@
[System.IO.File]::WriteAllText("D:\Claude_WorkSpace\.claude\skills\academic-suite\SKILL.md", $academicSkill, $utf8NoBom)

# 5. 封装 /video 技能（基于本地 Remotion 工程与原第 6 条规范包装的专属视频总入口）
$videoSkill = @'
---
name: video
description: 基于本地 Remotion 工程在 D:\Claude_WorkSpace\video\remotion_studio 中复用与扩展已有组件生成视频，并静默渲染输出至 D:\Claude_WorkSpace\Media_Outputs（日常做视频首选主入口）。本地配音默认使用 Python edge-tts 与 zh-CN-XiaoxiaoNeural（晓晓_标准）音色.
argument-hint: "[视频主题、画面内容、时长与输出文件名]"
---

# 纯 Remotion 视频生成与渲染工作流

用户视频任务需求：$ARGUMENTS

请严格按以下规范执行（追求稳定、复用已有组件、低 Token 消耗）：
1. **技能库与本地工具绝对路径（禁止现场瞎造）**：
   - 技能库目录：`D:\Claude_WorkSpace\.claude\skills`（执行任务前优先查阅本规范与同目录下的 `/remotion-*` 专项子技能规范）。
   - 视频生成统一使用本地 Remotion 在 `D:\Claude_WorkSpace\video\remotion_studio` 中复用已有组件生成，并输出至 `D:\Claude_WorkSpace\Media_Outputs`。
2. **单一 Remotion 引擎红线**：仅使用 Remotion 编写动效与合成代码，严禁调用 Seedance、可灵等任何外部收费或易 503 视频接口，也不维护外部视频密钥。
3. **复用已有组件与注册规范**：优先复用并扩展 `D:\Claude_WorkSpace\video\remotion_studio\src\` 中已有组件与样式风格；新组件写入 `src\` 并在 `src\Root.tsx` 注册（默认 1920x1080、30fps，除非用户另有指定）。如需字幕对齐（`@remotion/captions`）、多媒体音频或地图轨迹等专项能力，按需结合对应 `/remotion-*` 子技能规范编写。
4. **静默渲染命令**：进入 `D:\Claude_WorkSpace\video\remotion_studio` 执行：
   `pnpm exec remotion render src/index.ts <组件ID> "D:\Claude_WorkSpace\Media_Outputs\<输出文件名>.mp4" --log=error`
5. **结果验收**：确认 `D:\Claude_WorkSpace\Media_Outputs\<输出文件名>.mp4` 非空生成后，简洁汇报输出路径、时长帧数与画面结构。
'@
[System.IO.File]::WriteAllText("D:\Claude_WorkSpace\.claude\skills\video\SKILL.md", $videoSkill, $utf8NoBom)

# 6. 验证联接与已安装技能目录
Get-Item "$env:USERPROFILE\.claude" -Force | Select-Object Name, Attributes, Target
Get-ChildItem "D:\Claude_WorkSpace\.claude\skills" -Directory | Select-Object Name
```

验证标准：~/.claude 的 Attributes 包含 ReparsePoint 且 Target 指向 D:\Claude_WorkSpace\.claude；skills 目录中包含 academic-suite、video、find-skills、agent-browser、grill-me、grill-with-docs、design-mobile-apps 以及 remotion-* 系列子技能。

## 第四阶段：全套科研排版、UML 渲染与统计绘图工具链

### 1. 一键安装 MiKTeX、Temurin 21 JDK、Graphviz、Pandoc、plantuml.jar 与 Python 学术排版/统计绘图全套库

```powershell
winget install MiKTeX.MiKTeX EclipseAdoptium.Temurin.21.JDK Graphviz.Graphviz JohnMacFarlane.Pandoc -e --source winget --accept-package-agreements --accept-source-agreements
Invoke-WebRequest -Uri "https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar" -OutFile "D:\Claude_WorkSpace\tools\plantuml.jar"
$gvBin = "C:\Program Files\Graphviz\bin"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$gvBin*") {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$gvBin", "User")
}
$env:Path += ";$gvBin"
[Environment]::SetEnvironmentVariable("PLANTUML_JAR", "D:\Claude_WorkSpace\tools\plantuml.jar", "User")
python -m pip install --upgrade pip
python -m pip install requests matplotlib seaborn numpy pandas scipy python-docx python-pptx pillow edge-tts
```

### 2. 创建确定性高清 UML 渲染脚本 D:\Claude_WorkSpace\tools\uml_render.py

```python
import argparse, os, subprocess, sys
from pathlib import Path

PLANTUML_JAR = Path(os.getenv("PLANTUML_JAR", r"D:\Claude_WorkSpace\tools\plantuml.jar"))

def render_puml(src_path: Path, out_dir: Path):
    if not PLANTUML_JAR.exists():
        print(f"[ERROR] 找不到 {PLANTUML_JAR}", file=sys.stderr)
        sys.exit(1)
    out_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(
        [
            "java", "-DPLANTUML_LIMIT_SIZE=8192", "-jar", str(PLANTUML_JAR),
            "-tpng", "-charset", "UTF-8", "-o", str(out_dir.resolve()), str(src_path.resolve()),
        ],
        check=True,
    )
    print(f"[OK] PlantUML 渲染完成: {out_dir / (src_path.stem + '.png')}")

def render_dot(src_path: Path, out_dir: Path):
    out_dir.mkdir(parents=True, exist_ok=True)
    png_file = out_dir / f"{src_path.stem}.png"
    subprocess.run(["dot", "-Tpng", "-Gdpi=300", str(src_path.resolve()), "-o", str(png_file.resolve())], check=True)
    print(f"[OK] Graphviz 300DPI 渲染完成: {png_file}")

def main():
    parser = argparse.ArgumentParser(description="高清 UML 确定性渲染器")
    parser.add_argument("--src", required=True, help="输入的 .puml 或 .dot/.gv 文件路径")
    parser.add_argument("--outdir", default=r"D:\Claude_WorkSpace\Media_Outputs", help="输出目录")
    args = parser.parse_args()
    src = Path(args.src)
    out = Path(args.outdir)
    if src.suffix.lower() in (".puml", ".plantuml", ".iuml"):
        render_puml(src, out)
    elif src.suffix.lower() in (".dot", ".gv"):
        render_dot(src, out)
    else:
        print("[ERROR] 仅支持 .puml 或 .dot/.gv 格式", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()
```

## 第五阶段：写入极简全局规则与 VS Code 工作区授权

在 VS Code 中打开工作区 D:\Claude_WorkSpace（或将其加入可信工作区），并完成以下两步配置：

1. 将下方仅包含核心存储与语言红线的全局规范写入 D:\Claude_WorkSpace\.claude\CLAUDE.md（日常通用开发、写代码、跑脚本均轻装上阵；学术论文/PPT 规范已完整封装在 /academic-suite 中，视频规范已封装在 /video 中，按需斜杠触发即可）。

2. 将 D:\Claude_WorkSpace\Projects 与 D:\GitHub_Docs 设为 VS Code 可信工作区/文件夹，授权 Claude 直接读写 D 盘并运行本地脚本，避免每次弹窗确认。

```markdown
# 全局工作与存储硬规范

1. 语言与存储红线：始终使用简体中文回复。所有工程代码、论文源码与文档默认保存至 D:\Claude_WorkSpace\Projects；所有渲染图片、图表、UML 与视频默认输出至 D:\Claude_WorkSpace\Media_Outputs，严禁写入 C 盘。
```

## 第六阶段：日常标准用法、全链路验收与懒人 GitHub 发布

### 1. 在 VS Code 打开 D:\Claude_WorkSpace 工作目录与全链路学术交付验收

在 VS Code 中打开 D:\Claude_WorkSpace\Projects（或 D:\Claude_WorkSpace）并信任该工作区，执行一次 Developer: Reload Window 刷新斜杠技能索引，即可授权 Claude 直接读写 D 盘并执行本地 Python / PlantUML / MiKTeX / Remotion 工具链。通过 /academic-suite 发送以下指令即可一次性验收论文排版、PlantUML 渲染、300 DPI 绘图与答辩 PPT 生成：

```text
/academic-suite 请严格按照知网级学术交付规范，在 D:\Claude_WorkSpace\Projects 中完成一次全链路交付：撰写一篇中文计算机专业微论文（含中英文摘要、三级章节编号、学术三线表、图下表上编号、GB/T 7714 参考文献），同时编写并运行脚本渲染 1 张 PlantUML 系统时序图和 1 张 300 DPI 的 Python 实验对比折线图存入 D:\Claude_WorkSpace\Media_Outputs，最后将图文整合进规范排版的 paper_test.docx，并同步生成一份 5 页对应的学术汇报答辩 demo.pptx。
```

日常使用 /video 生成 Remotion 视频时，直接在 VS Code 的 Claude Code 输入框输入：

```text
/video 复用现有组件风格制作一段 15 秒“端-边-云协同推理架构”动态演示视频，输出到 lab_architecture.mp4
```

### 2. 懒人 GitHub 发布流（无需复制 Word 进仓库）

① 首次在 GitHub 网页建好仓库后，在本地拉取一次并完成登录授权：

```bat
mkdir D:\GitHub_Docs
cd /d D:\GitHub_Docs
git clone https://github.com/uwkwhdh/blog-posts.git
cd /d D:\GitHub_Docs\blog-posts
git push
```

② 日常发表新文章时，Word 放在任意目录无需复制进仓库，直接在 VS Code 版 Claude Code 中对 Claude 说：

```text
请把 D:\Docs\新文章.docx 转换为规范 Markdown 存入 D:\GitHub_Docs\blog-posts\posts\（图片提取到 posts/images/<短标题>/），仅执行 git add posts/ 与 git commit -m "publish: <文章标题>"；若当前环境无法直连推送，请给出推送命令。
```

③ 若无法直连推送，在本地 CMD 中运行：

```bat
cd /d D:\GitHub_Docs\blog-posts && git push
```

## 附录：已部署核心 Skill 作用与 VS Code Claude 窗口 /斜杠 调用方式

在 VS Code 版 Claude Code 对话框中输入「/技能名」即可按需触发对应技能（若输入 / 未及时弹出，先按 Ctrl + Shift + P 执行 Developer: Reload Window）：

**1. find-skills（搜索与推荐新 Skill）**

- 作用：根据你的自然语言需求检索 Skills.sh 生态中合适的技能并给出安装方式。
- 调用方式：/find-skills <你想实现的功能描述>
- 调用示例：/find-skills 帮我找适合做学术论文图表校验或 PDF 表格提取的 skill

**2. agent-browser（浏览器自动化操作）**

- 作用：控制无头浏览器打开网页、点击交互、填写表单或抓取提取网页数据（仅限网页端，不控制原生桌面客户端）。
- 调用方式：/agent-browser <目标网址与具体网页操作任务>
- 调用示例：/agent-browser 打开 https://skills.sh 提取当前排名前 10 的技能名称与安装量

**3. grill-me（方案深度追问与压力测试）**

- 作用：像严苛评审一样围绕你的想法、架构或代码实现连续追问，把漏洞和模糊边界挖出来。
- 调用方式：/grill-me <你的方案描述或目标>
- 调用示例：/grill-me 我打算用本地 Remotion + Edge-TTS 搭建自动教学视频生成流，请追问方案漏洞

**4. grill-with-docs（结合文档深度审稿与核对）**

- 作用：读取你指定的文档、需求或论文草稿，逐条追问逻辑缺口、实验指标缺失与细节矛盾。
- 调用方式：/grill-with-docs <文档路径与审阅重点>
- 调用示例：/grill-with-docs D:\Claude_WorkSpace\Projects\paper_draft.docx 请按审稿人标准追问实验设计漏洞

**5. design-mobile-apps（移动端界面与交互设计）**

- 作用：按移动端设计规范生成 App 页面布局、组件结构与前端实现代码。
- 调用方式：/design-mobile-apps <App 功能定位、页面需求与风格>
- 调用示例：/design-mobile-apps 设计一个科研文献收藏与每日速读移动端界面

**6. academic-suite（自定义封装：知网论文、学术 PPT 与科研图表全套规范）**

- 作用：完整封装知网中文计算机论文（.docx 三线表/宋体小四/GB/T 7714）、学术汇报 PPT（.pptx/Beamer）、PlantUML/Graphviz 确定性高清渲染与 300 DPI 统计图规范；仅在写论文、做答辩 PPT 或科研绘图时调用，不拖累日常开发。
- 调用方式：/academic-suite <论文撰写、PPT 制作或科研图表绘制任务>
- 调用示例：/academic-suite 根据 D:\Claude_WorkSpace\Projects\exp.csv 绘制 300 DPI 对比折线图并生成答辩 PPT

**7. Remotion 视频体系：自定义主入口 /video + 官方专项子技能 /remotion-\***

- 架构说明：Remotion 官方并没有单个叫 /remotion 的单体技能，而是拆分成了十几个专项子技能组合体；因此我们用 Remotion 加上本地工程与第六条视频规范封装出了专属统一入口 /video。
- 日常主入口调用（首选）：/video <视频主题、画面内容、时长与输出文件名>
  示例：/video 复用现有组件风格制作一段 15 秒“端-边-云协同推理架构”动态演示视频，输出到 lab_architecture.mp4
- 专项能力按需调用 /remotion-* 子技能（需要细分高级功能时叠加或单独触发）：
  - /remotion-captions（词级字幕生成与时间轴精确对齐）
  - /remotion-multimedia（音视频、配音轨与图片素材嵌入合成）
  - /remotion-maps（地图路径与地理可视化动画）
  - /remotion-saas（SaaS 产品演示与数据看板动画）
  - /remotion-best-practices / /remotion-create / /remotion-markup / /remotion-elements / /remotion-interactivity / /remotion-render / /remotion-studio / /remotion-docs / /remotion-license / /remotion-skills / /remotion-upgrade
