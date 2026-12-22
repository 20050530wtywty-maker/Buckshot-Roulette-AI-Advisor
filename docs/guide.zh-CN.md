# 恶魔轮盘 AI 助手安装教程

[中文主页](../README.zh-CN.md) · [English](guide.md)

本教程适用于英文版 v1.1.0。需要 Windows 10 / 11（64 位）和 Steam 版《恶魔轮盘》，仅支持单人无尽模式。想用中文界面请下载[中文版 v1.0.0](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/tag/v1.0.0)。

## 安装

**已安装中文版？** 先退出游戏，用原版的「恶魔轮盘助手.exe」点击左下角「卸载助手」。英文版不能直接覆盖旧版。

1. 退出游戏。右键[英文版安装包](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/download/v1.1.0/Buckshot-Roulette-AI-Advisor-Windows-x64.zip)，选择「全部解压缩」。
2. 打开 **Setup.exe** 核对游戏目录。没找到时点 **Browse**，选中 `Buckshot Roulette.exe`。
3. 点击 **Install**。安装完成后关闭安装器，从 Steam 启动游戏。
4. 进入**单人无尽模式**，轮到你时左上角应显示 **64 nodes** 和行动建议。

![英文安装器窗口，游戏目录右侧为 Browse，右下角为 Install](installer-en.png)

*你的游戏路径可能与图中不同。核对目录后，点击右下角的 Install。*

请保留 `Setup.exe` 用于修复和卸载。在 Steam 库中右键游戏，选择「管理 → 浏览本地文件」。如果看到 `Buckshot Roulette_windows`，打开它就能找到游戏主程序。

## 怎么用

**推荐进游戏先按 F7。** 每次启动默认为 F6。根据提示操作一步，等动画结束再看下一条建议。

| 按键 | 功能 |
| --- | --- |
| F5 | 纯模型，直接给出建议。 |
| F6 | 默认的 64 节点搜索。 |
| F7 | 全仓遍历，换弹时用模型估值。 |
| F8 | 显示或隐藏提示。 |
| F9 | 切换精简和详细显示。 |

按 **F6** 或 **F5** 可取消当前搜索并切换模式。部分笔记本需配合 **Fn** 键。

## 提示怎么看

- **Live shell 75%** 表示当前这发有 75% 概率是实弹，和整局胜率无关。
- **Use Adrenaline** 和 **Steal Handsaw** 同时出现时，先用肾上腺素，再选庄家的手锯。进入选道具阶段后只保留第二行。
- **Snapshot** 表示求解器仅根据当前局面计算。

## 常见问题

<details>
<summary>为什么轮到我时看不到建议？</summary>

发牌和装弹结束后按 **F8** 检查提示是否隐藏。只有单人无尽模式下轮到你行动时才有提示。如果仍然没有，退出游戏，打开 **Setup.exe**，核对目录后点 **Check and repair**。

</details>

<details>
<summary>求解异常、历史不足或记牌不同步</summary>

遇到 **Solver error**，按当前模式键重试，或按 **F5** 直接看模型建议。复杂局面可能触及求解进程 1 GiB 的内存上限，单凭这个提示无法确定原因。

遇到 **Missing history** 或 **Shell count out of sync**，等待重新发牌或换弹。

</details>

<details>
<summary>发现其他版本或文件冲突</summary>

用旧版本自带的安装器卸载。不要删除整个 `override.cfg`，其他插件也可能用它。如果无法写入，先关闭游戏及其他管理工具，再检查目录权限。

</details>

<details>
<summary>Windows 提示未知发布者</summary>

程序没有数字签名。请从项目发布页下载，用下方 SHA-256 核对解压后的 `Setup.exe`，不要关闭系统防护。

</details>

<details>
<summary>哪些文件会发生变化？</summary>

安装器会添加 `TurnAdvisor` 文件夹，在 `override.cfg` 里添加自动加载项。请保留 `install.dat` 和备份文件 `override.cfg.before-TurnAdvisor-share.bak`，备份文件名末尾可能带编号。

安装器使用 .NET Framework 4.x。F6 和 F7 按需启动本机 `solver.exe`，通过临时目录传递公开局面和建议。退出单人场景或长时间空闲后，进程会自动结束。

</details>

## 卸载

退出游戏，重新打开本版 **Setup.exe**，核对游戏目录后点 **Uninstall** 并确认。其他插件和配置备份会保留。

## Setup.exe 校验值（SHA-256）

```text
F67435052B37B09383380ABC3CC19148AB429A77D85C96E748404BBC67091B6A
```
