[README.md](https://github.com/user-attachments/files/36629569/README.md)
# EB8000 Generator · 威纶通触摸屏工程生成器

**用中文描述画面，或导入信捷 XC 工程、PLC 点表，直接生成可在 EasyBuilder8000 中继续编辑的 `.mtp` 工程。**

生成器在本地创建画面、分页、绑定地址并回读校验，无需已有触摸屏模板，也无需用鼠标自动操作编辑器。一个压缩包包含 **AI Skill、中文图形界面和命令行**，三种入口共用同一套生成器。

[获取 eb8000-generator.zip](./eb8000-generator.zip) · [快速上手](#快速上手) · [用 AI 生成画面](#用-ai-生成画面) · [导入 PLC 程序或点表](#从-plc-程序或点表生成) · [支持范围](#支持范围)

> 适用于 **EasyBuilder8000**。输出为 `.mtp` 源工程，不生成 EasyBuilder Pro 的 `.emtp` 或 `.cmtp`，也不转换已有触摸屏工程。

## 快速上手

准备一台 Windows 电脑和 Python 3.12。使用图形界面还需要 Tk。先用屏内变量做一个两页工程，**不用接 PLC，也不用安装 AI 助手**。

### 1. 解压并自检

下载上方的 `eb8000-generator.zip`，在压缩包所在目录打开 PowerShell。若已解压，直接进入包含 `eb8000.cmd` 的 `scripts` 目录，从 `setup.cmd` 开始。

```powershell
Expand-Archive -LiteralPath .\eb8000-generator.zip -DestinationPath .
Set-Location .\eb8000-generator\scripts
.\setup.cmd
.\eb8000.cmd --self-test
```

首次安装会创建 `.venv`，从 Python 包源安装 PyYAML 和 jsonschema。自检输出 `PASS` 后就可以离线生成。生成和浏览预览无需安装 EasyBuilder8000，编辑、编译 `.mtp` 时再使用原厂软件。

### 2. 生成第一个工程

**用界面**　双击 `gui.cmd`，选择「中文需求」和屏型 `TK6070iP`，粘贴下面两行，选择已有的保存目录，点击「生成并验证」。

```text
看板：运行指示灯 LB7、显示目标件数 LW8
设置：目标件数数值输入 LW8 范围1到500
```

**用命令行**　在同一个 `scripts` 目录执行下面的命令，效果相同。

```powershell
.\eb8000.cmd --panel TK6070iP --text "看板：运行指示灯 LB7、显示目标件数 LW8；设置：目标件数数值输入 LW8 范围1到500" --out .\outputs\demo
```

### 3. 验证两个页面共用一个数值

打开结果目录里的 **`preview.html`**。上面命令的结果在 `outputs\demo`，图形界面可点「打开结果文件夹」。

1. 在「看板」点「下一页」，进入「设置」。
2. 将目标件数改为 `120` 并确认，再点「上一页」。
3. 看板上的目标件数应显示 `120`。两页共用屏内寄存器 `LW8`，运行指示灯则单独读取 `LB7`。

用 EasyBuilder8000 打开同目录的 **`project.mtp`**，即可继续修改画面。

命令行的 `--out` 必须指向尚不存在的目录。重复运行时换一个目录名，或省略 `--out`，程序会在 `outputs` 下按时间新建目录。

## 用 AI 生成画面

从原始 ZIP 解压一份，将 **整个 `eb8000-generator` 文件夹** 放入助手的技能目录，保留 `SKILL.md`、`agents`、`references` 和 `scripts`。在安装位置的 `scripts` 目录运行 `setup.cmd`，再让助手加载技能。无需单独配置 MCP 服务。

在支持 Skill 和本地脚本执行的助手中，可以这样提需求。

> 使用 `eb8000-generator` 给 TK6070iP 做两页画面。首页显示运行状态和目标件数，第二页允许设置目标件数，范围 1 到 500。用屏内变量，两个页面共用同一个目标件数。生成后给我可编辑工程、预览和点位对照表。

助手负责把自然语言整理成页面、元件和地址。直接使用图形界面或命令行时，按上面的「页名：元件、元件」格式填写。多页可用换行或分号分隔，也可将需求保存成 UTF-8 文本，通过 `--request` 传入。

## 从 PLC 程序或点表生成

以下命令都在 `scripts` 目录执行。串口、波特率和站号用于配置生成的工程，生成过程中不会连接设备。

### 信捷 XC 工程

将示例路径换成自己的 `.xcp` 文件。单独导入时默认生成只读监控画面。

```powershell
.\eb8000.cmd --panel TK6070iP --plc ".\machine.xcp" --port COM1-RS232 --baud 19200 --station 1 --out .\outputs\xc
```

支持未加密的单 CPU 信捷 XC 工程。生成器提取主程序中直接引用的地址和注释，不展开间接寻址、块范围或函数体，也不会推断整套设备的操作流程。

**少了点位怎么办？** 先查看 `未绑定.csv` 的「原因」列。例如，`T8` 既可能表示定时器触点，也可能用于读取计时值。若只需要触点通断，可在上面的命令中加 `--timer-bits`，并换一个输出目录。此选项不显示计时值，当前也不绑定 `C` 计数器。

### CSV 点表

将下面的内容保存为 UTF-8 编码的 `points.csv`。`BOOL` 表示单个位，`WORD` 表示无符号 16 位单字。

```csv
address,name,datatype
M7,运行,BOOL
D8,当前件数,WORD
```

下面用信捷 XC 驱动 `66` 演示按名称选点。程序会把「运行」绑定到 `M7`，把「当前件数」绑定到 `D8`。遇到重名时，请在需求中写明地址。

```powershell
.\eb8000.cmd --panel TK6070iP --plc .\points.csv --driver 66 --port COM1-RS232 --baud 19200 --station 1 --text "看板：运行指示灯、显示当前件数" --out .\outputs\points
```

也可导入 TSV、TXT、XLSX 和部分 PLCopen / TIA XML 点表。`--plc` 输入上限为 16 MiB。Excel 文件请只保留一张目标点表，并将公式转换为值。

## 支持范围

### 触摸屏

按铭牌和编辑器中的机型组选择 `--panel`。同一分辨率可能对应多个机型。

| 分辨率 | 支持的机型组，共 11 组 |
| --- | --- |
| 320 × 234 | `MT6056i` |
| 480 × 272 | `MT6050iP`、`MT8050i`、`TK6050iP` |
| 800 × 480 | `MT6070iH2`、`MT6070iH5`、`TK6070iH`、`TK6070iP`、`TK6100i`、`TK8100i` |
| 800 × 600 | `MT8104iH` |

### PLC 与通讯驱动

内置 **310 条设备与协议目录**，用于检索和选型。目前能直接读取的 PLC 源工程为信捷 XC 的 `.xcp`。其余型号可按下表选择点表导入、只读配置或未绑定预览。

| 模式 | 能生成什么 | 主要限制 |
| --- | --- | --- |
| 本机演示 | 屏内 `LB`、`LW` 变量，可跨页共用 | 不连接 PLC |
| 信捷 XC · `66` | 绑定 `X/Y/M/S/D`，单独导入时加 `--timer-bits` 可读 `T` 触点 | COM1 RS-232，9600 或 19200，8E1，站号 1–255 |
| 三菱 FX · `10` | FX0S、FX0N、FX1S、FX1N、FX2 的 `X/Y/M/D` 只读配置 | 仅 `TK6070iP`，`--serial-draft`，COM2 四线 RS-485 |
| Modbus RTU · `4` | `0x-1`、`1x-1`、`3x-1`、`4x-1` 等只读地址 | 仅 `TK6070iP`，`--serial-draft`，COM2 两线 RS-485 |
| 其他驱动预览 | 用 `--review` 将原地址作为标签，画面使用本机变量 | 页面标有「未绑定」，不能监控现场 |

`--serial-draft` 使用驱动目录的默认通讯参数。请在编辑器里复核设备、串口、站号和地址。可用以下命令查型号与驱动。

```powershell
.\eb8000.cmd --list-panels
.\eb8000.cmd --find-driver FX1N
.\eb8000.cmd --help
```

**写入范围**　信捷 XC 写入元件必须在需求中注明地址，并通过 `--allow-write` 逐点授权。仅支持 `M0–M999` 置位请求和 `D0–D999` 无符号数值输入。命令与反馈使用不同地址，PLC 程序负责清除请求和执行互锁。

## 生成后看哪些文件

| 文件 | 用途 |
| --- | --- |
| `project.mtp` | 在 EasyBuilder8000 中编辑、编译 |
| `preview.html` | 在本机浏览器预览布局和交互 |
| `点位对照.csv`、`未绑定.csv` | 核对元件、地址、读写方式及未采用的点位 |
| `工程说明.txt`、`summary.json` | 查看机型、驱动、页数、写入地址和提示 |
| `validation_report.json`、`manifest.json` | 查看结构、分页、地址回读结果及文件校验值 |

**验证记录**　`1.88-public` 的 Skill 包通过 22 项离线测试。同版本生成器的 18 份样例覆盖 11 组屏型，在 EasyBuilder8000 4.65.16 中编译均为 0 错误、0 警告。测试未连接实机。生成器不自动编译或下载，实际通讯和按钮动作需另行验证。

**反馈问题**　请附上屏型、驱动编号、最小可复现需求和报错信息。输出目录中的 `inputs`、点位表和工程文件可能包含原始需求、地址及注释，请先脱敏。

## 许可证

本项目采用 [MIT 许可证](./LICENSE)。
