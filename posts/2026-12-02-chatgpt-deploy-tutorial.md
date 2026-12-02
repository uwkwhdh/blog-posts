---
title: "全新 Windows 笔记本：代理、ChatGPT/CC Switch、Codex 与学术绘图/Word 环境完整部署教程"
date: 2026-12-02
---

# 全新 Windows 笔记本：代理、ChatGPT/CC Switch、Codex 与学术绘图/Word 环境完整部署教程

## 一、 代理（“梯子”）准备与节点选择

- 选择明确支持 GPT 的代理节点：北方地区建议优先挂日本东京节点，南方地区建议优先挂台湾等低延迟可用节点；建议使用支持规则分流或系统代理/TUN 模式的客户端（如 Clash Verge Rev）。

- 区分 PowerShell 权限：安装系统级组件时可打开“管理员：Windows PowerShell”；日常写代码、编译、画图或生成 Word 论文时，建议使用普通权限的 Windows PowerShell，避免管理员权限提示与权限混乱。

- 完成账号与客户端登录：注册 OpenAI 账号并前往 platform.openai.com 获取个人 GPT 密钥；从微软商店下载 ChatGPT 客户端，选择其他登录方式并使用 GPT 密钥登录，完成后可在 Windows 右下角托盘关闭 ChatGPT 后台进程，再开启代理节点重新登录验证。

## 二、 安装 CC Switch 与获取视频/中转站密钥

- 安装 CC Switch：前往 ccswitch.io/en/download 下载并安装 CC Switch，用于在本地统一管理 AI 编程工具的 Provider 配置与路由。

- 获取 Sidrune（Seedance）密钥：打开 Sidrune（https://cn.sidrune.ai）模型广场，点击 Seedance 分类，查看可用模型（如 doubao-seedance-2-5-260628、doubao-seedance-2-0-260128、doubao-seedance-2-0-fast-260128、doubao-seedance-2-0-mini-260615）及底部的分组倍率；随后进入控制台 -> 接入与调用 -> API 密钥 -> 创建密钥，复制生成的 sk- 密钥（若密钥曾截图或明文暴露，应及时重新生成并删除旧密钥）。

- 获取可灵 Kling 密钥（可选）：登录可灵 AI 开放平台（https://klingai.kuaishou.com/）或国际版控制台（https://klingai.com/global/dev），购买 API 资源包（网页版会员积分与 API 额度通常独立结算），并在 API 密钥管理中创建并保存密钥。

- 在 CC Switch 中接入 Codex：打开 CC Switch 的 Codex 面板，配置供应商接口地址（注意带 /v1）与密钥，启用后重启 Codex 桌面客户端或终端会话。

## 三、 初始化 D:\\WorkSpace 目录、迁移旧配置与设置环境变量

```text
D:\WorkSpace\
├── .codex\ # 迁移后的 Codex 配置、登录态、会话历史、缓存与 Skills
│ ├── config.toml
│ └── skills\
├── Projects\ # 写代码、修 Bug、学术论文（LaTeX）、学术 PPT 工程目录
└── Media_Outputs\ # Remotion 渲染的 MP4、可灵/Seedance 生成的视频、学术图表与插图
```

### 1. 创建目录与初始 config.toml

```powershell
New-Item -ItemType Directory -Force -Path "D:\WorkSpace\.codex\skills", "D:\WorkSpace\Projects", "D:\WorkSpace\Media_Outputs" | Out-Null
New-Item -ItemType File -Force -Path "D:\WorkSpace\.codex\config.toml" | Out-Null

$tomlContent = @'
model = "gpt-6.2-sol"
model_provider = "relay"
model_reasoning_effort = "high"

[model_providers.relay]
name = "CustomRelay"
base_url = "https://你的中转站地址/v1"
env_key = "RELAY_API_KEY"
wire_api = "responses"
'@

Set-Content -Path "D:\WorkSpace\.codex\config.toml" -Value $tomlContent -Encoding UTF8
Get-ChildItem "D:\WorkSpace\.codex" -Force | Select-Object Name, Mode, Length
```

**验证标准：**skills 的 Mode 包含 d（目录）；config.toml 的 Mode 为 -a---（文件）且 Length 大于 0。

### 2. 安全迁移 C 盘原有 .codex 数据

```powershell
$src = Join-Path $env:USERPROFILE ".codex"
$dst = "D:\WorkSpace\.codex"

if (Test-Path $src) {
robocopy $src $dst /E /XJ /XF "config.toml"
Write-Host "迁移完成，Robocopy 状态码: $LASTEXITCODE"
} else {
Write-Host "C盘原目录不存在或尚未生成，无需复制旧文件，直接使用D盘新目录即可。"
}
```

**验证标准：**Robocopy 状态码小于 8（通常显示 0、1 或 2 均为正常）。

### 3. 设置 CODEX\_HOME 与 RELAY\_API\_KEY 环境变量

```powershell
[Environment]::SetEnvironmentVariable("CODEX_HOME", "D:\WorkSpace\.codex", "User")
[Environment]::SetEnvironmentVariable("RELAY_API_KEY", "sk-填入你的中转站密钥", "User")

# 同步更新当前终端会话
$env:CODEX_HOME = "D:\WorkSpace\.codex"
$env:RELAY_API_KEY = "sk-填入你的中转站密钥"
Get-ChildItem Env:CODEX_HOME
```

**验证标准：**输出值显示为 D:\\WorkSpace\\.codex。执行完成后建议注销并重新登录 Windows 账户，或重启电脑，使图形化客户端读取到最新的用户环境变量。

## 四、 安装 LaTeX、UML 渲染器、Word 导出与 Python 学术绘图栈

### 1. 安装系统级工具（管理员 PowerShell）

```powershell
winget install --id=MiKTeX.MiKTeX -e --accept-package-agreements --accept-source-agreements
winget install --id=Graphviz.Graphviz -e --accept-package-agreements --accept-source-agreements
winget install --id=JohnMacFarlane.Pandoc -e --accept-package-agreements --accept-source-agreements
winget install --id=EclipseAdoptium.Temurin.21.JDK -e --accept-package-agreements --accept-source-agreements
```

### 2. 配置 MiKTeX、补充 dot 路径并下载 PlantUML（新开 PowerShell）

```powershell
initexmf --set-config-value [MPM]AutoInstall=1
$env:PATH += ";C:\Program Files\Graphviz\bin"

New-Item -ItemType Directory -Force -Path "D:\WorkSpace\tools" | Out-Null
Invoke-WebRequest -Uri "https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar" -OutFile "D:\WorkSpace\tools\plantuml.jar"
```

### 3. 安装 Python 学术绘图与 Word 文档库

```powershell
python -m pip install --upgrade pip
python -m pip install matplotlib seaborn numpy pandas scipy python-docx pillow
```

### 4. 一键自检环境是否完整

```powershell
Get-Item "D:\WorkSpace\tools\plantuml.jar" | Select-Object Name, Length, LastWriteTime
pdflatex --version
java -version
dot -V
pandoc --version
python -c "import matplotlib, seaborn, numpy, pandas, docx, PIL; print('Python academic & docx stack OK')"
```

**验证标准：**plantuml.jar 大小正常（通常大于 10 MB），pdflatex、java、dot、pandoc 均能正常输出版本号，且最后一行打印 Python academic & docx stack OK。

## 五、 写入双视频引擎配置与全局规范（config.toml & AGENTS.md）

```powershell
$codexHome = "D:\WorkSpace\.codex"
$configPath = "$codexHome\config.toml"

$seedanceKey = "sk-替换为你的Seedance真实密钥"
$klingKey = "替换为你的可灵API_Key"

$configContent = @"
model = "gpt-6.2-sol"
model_provider = "relay"
model_reasoning_effort = "high"

[model_providers.relay]
name = "CustomRelay"
base_url = "https://cn.sidrune.ai/v1"
env_key = "RELAY_API_KEY"
wire_api = "responses"

[desktop]
appearanceTheme = "light"
projectlessWorkspaceRoot = 'D:\WorkSpace\Projects'
localeOverride = "zh-CN"

[windows]
sandbox = "unelevated"

[mcp_servers.seedance]
command = "npx"
args = ["-y", "openai-video-mcp"]
env = { OPENAI_API_KEY = "$seedanceKey", OPENAI_BASE_URL = "https://cn.sidrune.ai/v1", VIDEO_MODEL = "doubao-seedance-2-5-260628" }

[mcp_servers.kling]
command = "npx"
args = ["-y", "kling-mcp-server"]
env = { KLING_API_KEY = "$klingKey" }
"@

Set-Content -Path $configPath -Value $configContent -Encoding UTF8

$agentsContent = @"
# 全局工作与学术规范

1. **学术论文与 Word 交付**：撰写完整学术论文时，优先输出可直接编辑与提交的 Word（.docx）文档（结合 python-docx 或 pandoc 生成规范标题、摘要、章节编号、公式/表格与参考文献），同时保留可追溯的源码/草稿文件。
2. **可提交级 UML 流程图规范**：绘制 UML 图（时序图、类图、活动图、用例图、组件图等）时，必须先编写规范的 PlantUML（.puml）或 Mermaid/Graphviz 源码，调用本地 D:\WorkSpace\tools\plantuml.jar（或 dot）渲染为高分辨率 PNG/SVG 图片并落盘保存，确保箭头语义、泳道/边界、中文标签无重叠与乱码后再嵌入 Word 论文，严禁仅留未渲染的纯文本源码或用字符框凑合。
3. **严谨图表红线（严禁 AI 瞎画）**：统计图、折线图、热力图、实验对比图和数学函数图像，必须使用 Python（matplotlib / seaborn / pandas）或 LaTeX（TikZ / PGFPlots）编写脚本精确生成高 DPI 图像，严禁直接调用图像生成模型绘制带数据或文字标签的图表。
4. **程序化演示动画**：需要制作数据动态演进、代码原理讲解、软件界面交互或信息图视频时，优先调用已安装的 Remotion 技能编写 React 视频工程渲染。
5. **写实与创意视频双引擎（余额优先与欠费熔断机制）**：
- 选型优先级：若系统或接口支持查询余额，优先使用当前仍有可用余额的引擎；在均可用时，日常概念演示与快速成片优先走 Sidrune 中转站（https://cn.sidrune.ai/v1）调用 doubao-seedance-2-5-260628，电影光影空镜或明确指定可灵时调用 kling MCP 服务。
- 欠费立即熔断（严禁擅自切换扣费）：在调用任意视频引擎（Seedance 或可灵）过程中，一旦返回余额不足、额度耗尽、资源包过期或支付/鉴权失败（如 402、insufficient_quota、余额不足提示等），必须立即中止当前视频生成任务，严禁擅自切换到另一个引擎继续扣费，并立刻向用户汇报具体是哪个引擎没钱了，询问用户下一步操作（例如充值后再试，或明确授权改用另一个引擎）。
"@

Set-Content -Path "$codexHome\AGENTS.md" -Value $agentsContent -Encoding UTF8
Write-Host "完整 config.toml 与 AGENTS.md 已写入！" -ForegroundColor Green
```

## 六、 日常变更中转站域名、密钥与收尾验证

- 后续更新中转站域名：直接编辑 D:\\WorkSpace\\.codex\\config.toml，修改 base\_url = "https://cn.sidrune.ai/v1"（或新的中转站 /v1 地址）。

- 后续更新中转站密钥：在 PowerShell 中运行 \[Environment\]::SetEnvironmentVariable("RELAY\_API\_KEY", "sk-填入你的新中转站密钥", "User") 与 $env:RELAY\_API\_KEY = "sk-填入你的新中转站密钥"。

- 收尾验证：重启 Codex 客户端后，在 D:\\WorkSpace\\Projects 中测试让 Codex 生成一份包含实验图表、渲染后 UML 图片与 .docx 论文的完整任务，打开生成的 .docx 检查图表清晰度、中文字体、公式编号与目录结构后再提交。

- 在 D:\\WorkSpace\\Projects 中测试让 Codex 生成一份包含实验图表、渲染后 UML 图片与 .docx 论文的完整任务，打开生成的 .docx 检查图表清晰度、中文字体、公式编号与目录结构后再提交，三五百字即可，但是要将不同格式都用一下，证明你有足够能力生成符合知网要求的中文计算机专业论文。
