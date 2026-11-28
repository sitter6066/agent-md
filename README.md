# agent-md

个人通用规则与仓库根规则模板。每份文件均可单独下载，并保存为自定义文件名或路径。

| 文件 | 用途 | 使用方式 |
| --- | --- | --- |
| [AGENTS.global.md](AGENTS.global.md) | 跨项目的判断、沟通、修改、授权、验证、协作与交付要求 | 下载后按使用工具的规则入口放置，正式文件名使用 `AGENTS.md` |
| [AGENTS.repository.md](AGENTS.repository.md) | 项目环境、目录、命令、接口、产物与验收入口模板 | 填写“待核验”字段后作为项目根目录的 `AGENTS.md` |


### 下载个人通用规则

保留原文件名：

```powershell
curl.exe -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -o ".\AGENTS.global.md"
```

保存为自定义文件名：

```powershell
curl.exe -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -o ".\my-global-rules.md"
```

### 下载仓库根规则模板

保留原文件名：

```powershell
curl.exe -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.repository.md" -o ".\AGENTS.repository.md"
```

在目标项目根目录执行，保存为 `AGENTS.md`：

```powershell
curl.exe -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.repository.md" -o ".\AGENTS.md"
```

### 指定保存目录

修改 `-o` 后的路径即可；`--create-dirs` 自动创建路径中缺少的目录，含空格的路径保留引号。

```powershell
curl.exe -fL --create-dirs "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -o "D:\Agent Rules\personal-rules.md"
```

### 没有 curl.exe 时使用 PowerShell 原生命令

`-OutFile` 后填写本地文件名或路径；使用已有目录。

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -OutFile ".\my-global-rules.md"
```

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.repository.md" -OutFile ".\AGENTS.md"
```

## Linux：Bash

运行环境需要安装 `curl`。

### 下载个人通用规则

保留原文件名：

```bash
curl -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -o "./AGENTS.global.md"
```

保存为自定义文件名：

```bash
curl -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -o "./my-global-rules.md"
```

### 下载仓库根规则模板

保留原文件名：

```bash
curl -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.repository.md" -o "./AGENTS.repository.md"
```

在目标项目根目录执行，保存为 `AGENTS.md`：

```bash
curl -fL "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.repository.md" -o "./AGENTS.md"
```

### 指定保存目录

```bash
curl -fL --create-dirs "https://raw.githubusercontent.com/sitter6066/agent-md/main/AGENTS.global.md" -o "./agent rules/personal-rules.md"
```

## 修改下载对象与本地文件名

| 需要调整的内容 | 修改位置 |
| --- | --- |
| 选择个人通用规则 | URL 最后使用 `AGENTS.global.md` |
| 选择仓库根规则模板 | URL 最后使用 `AGENTS.repository.md` |
| 修改本地文件名或保存目录 | 修改 curl 的 `-o` 参数，或 PowerShell 的 `-OutFile` 参数 |
| 固定某个版本 | 将 URL 中的 `main` 替换为仓库实际存在的标签或完整提交 SHA |

curl 参数：`-f` 在 HTTP 错误时返回失败；`-L` 跟随重定向；`-o` 指定本地输出文件；`--create-dirs` 创建输出路径所需的目录。下载到文件的方式保留源文件字节，适合包含中文的 Markdown。

## 填写仓库规则

打开下载的 `AGENTS.repository.md`，依据项目 README、构建配置、CI 工作流和已有脚本核验环境、目录、命令及接口。将确认的信息及依据位置填入表格，按项目裁剪已确认不适用的条目。

## 本地复测

测试需要 Python 3.9 及以上和 curl，通过临时的本地 HTTP 服务验证单文件下载、改名、创建目录、重定向、覆盖行为和文件内容一致性。测试文件写入系统临时目录。

Linux：

```bash
python3 -B -m unittest discover -s tests -v
```

Windows PowerShell：

```powershell
py -3 -B -m unittest discover -s tests -v
```

Windows 实测还需要 `powershell.exe` 或 `pwsh` 以及 `curl.exe`；测试会按当前系统运行对应的 README 命令，并明确标记另一系统的检查为跳过。当前打包时的执行结果见 [VALIDATION.md](VALIDATION.md)。

## 命令参考

- [curl 参数手册](https://curl.se/docs/manpage.html)
- [Microsoft：Windows 上的 curl](https://learn.microsoft.com/en-us/windows/curl/)
- [Microsoft：Invoke-WebRequest](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-5.1)

