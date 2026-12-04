# 电源方案切换器 · PowerSwitcher v1.0

Windows 电源方案管理工具，单文件 exe，无需安装、无外部依赖（Python 运行时已内嵌）。

## 解决什么问题

Windows 会隐藏或删除部分电源方案，笔记本 OEM 镜像尤其常见——控制面板里只剩「平衡」，高性能、节能、卓越性能全不见了。
这个工具把方案重新建出来，并且可以一键切换方案 + 电源模式。

## 功能

| 功能 | 说明 |
|---|---|
| 方案列表 | 列出全部电源方案，标出当前使用中的那个 |
| 切换方案 | 选中后点「应用选中方案」，也支持双击列表项 |
| 创建内置方案 | 高性能 / 卓越性能 / 节能 / 平衡，系统缺失时一键重建 |
| 删除方案 | 删除自定义方案（正在使用的不能删） |
| 查看配置详情 | 显示该方案的最小/最大处理器状态、PCIe 链路省电设置 |
| 电源模式 | 设置 Windows 11 叠加层：最佳能效 / 平衡 / 最佳性能 |
| 一键预设 | 游戏模式（高性能 + 最佳性能）、省电模式（平衡 + 最佳能效） |

## 使用

1. 双击 `PowerSwitcher.exe`
2. 会弹 UAC，点「是」（修改电源方案必须管理员权限）
3. 首次启动需要 1~3 秒解压自身，属正常
4. 切换立即生效，不需要重启

## 注意

- 每次启动都会请求管理员权限，这是硬性要求，无法绕过
- 「高性能」方案会让 CPU 保持满频，笔记本插电玩游戏时才建议使用；电池下耗电和发热都会明显增加
- 删除系统内置方案后可能无法恢复原样，建议只删自己创建的副本
- 电源模式（叠加层）是 Windows 11 特性，Windows 10 上该按钮会报错

## 文件

| 文件 | 用途 |
|---|---|
| `dist/PowerSwitcher.exe` | 成品程序（桌面也有一份） |
| `power_switcher.py` | 源码，纯标准库，可直接用 Python 运行 |
| `power.ico` | 程序图标 |
| `make_icon.py` | 图标生成脚本 |
| `PowerSwitcher.spec` | PyInstaller 打包配置 |

## 从源码运行 / 重新打包

```powershell
# 直接运行（需要带 tkinter 的 Python）
F:\Programs\Python\pythoon311\python.exe power_switcher.py

# 重新打包
power-tool\.venv\Scripts\python.exe -m PyInstaller --noconfirm --onefile --windowed `
  --uac-admin --icon power.ico --name PowerSwitcher power_switcher.py
```

自检模式（不开窗口，验证环境）：

```powershell
PowerSwitcher.exe --selftest
```

会在 exe 同目录生成 `selftest_result.txt`。

## 技术说明

所有底层操作通过 `powercfg.exe` 完成，不写注册表、不改系统文件：

- 枚举方案：`powercfg /list`
- 切换：`powercfg /setactive <GUID>`
- 创建：`powercfg /duplicatescheme <模板GUID>`
- 删除：`powercfg /delete <GUID>`
- 电源模式：`powercfg /overlaysetactive <GUID>`
- 读取子项：`powercfg /query <GUID> SUB_PROCESSOR PROCTHROTTLEMIN`

内置模板 GUID：

| 方案 | GUID |
|---|---|
| 平衡 | `381b4222-f694-41f0-9685-ff5bb260df2e` |
| 高性能 | `8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c` |
| 节能 | `a1841308-3541-4fab-bc81-f71556f20b4a` |
| 卓越性能 | `e9a42b02-d5df-448d-aa00-03f14749eb61` |

电源模式 GUID：

| 模式 | GUID |
|---|---|
| 最佳能效 | `961cc777-2547-4f9d-8174-7d86181b8a7a` |
| 平衡 | `00000000-0000-0000-0000-000000000000` |
| 最佳性能 | `ded574b5-45a0-4f42-8737-46345c09c238` |
