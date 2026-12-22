# Buckshot Roulette AI Advisor · 恶魔轮盘 AI 助手

[下载中文版](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/download/v1.0.0/Buckshot-Roulette-AI-Advisor-Windows-x64.zip) · [英文版安装教程](docs/guide.zh-CN.md) · [反馈问题](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/issues) · [English](README.md)

给《恶魔轮盘》**单人无尽模式**做的 AI 决策助手，在本机离线运行。它只根据玩家能知道的信息给出下一步建议，不偷看弹序、下一轮道具的数量和种类，也不读取对手的隐藏信息。

<details>
<summary>安装器未签名，点此查看运行前如何校验文件</summary>

下载并解压[中文版 v1.0.0](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/tag/v1.0.0)，在解压后的文件夹里打开 PowerShell，运行以下命令。

```powershell
(Get-FileHash -LiteralPath '.\恶魔轮盘助手.exe' -Algorithm SHA256).Hash
```

核对结果是否与下方的 SHA-256 一致。如果不同，请勿运行安装器。

```text
857F91D962AB8917EDDE1E3A3F03845211A39F0FEB49EF7DB6D1DA15D138F000
```

</details>

本来只是个半成品，想着拿去打一局试试水，结果第一把就打到了 **800 多亿**。在冲击 1600 亿的路上暴毙了。😋

寻思着都能打到这儿了，我也懒得再调了，干脆当成品发出来吧。于是就有了 v1.0.0。

**想用英文界面？** [英文版 v1.1.0](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/tag/v1.1.0) 使用相同的模型和求解器。切换版本前先用旧版安装器卸载。

![英文版游戏画面，64 节点模式下本发实弹概率为 50%，建议射击庄家](docs/advisor-en.png)

*图中是英文版。下载上方的中文版后，左上角会显示中文建议。*

<details>
<summary>实战记录 · 早知道不加倍了</summary>

![选择加倍时屏幕显示的金额为 163,347,169,280](https://github.com/user-attachments/assets/5cc5d5b2-2200-4661-9dea-85cee84618e5)

</details>

## 中文版怎么用

支持 Steam 版《恶魔轮盘》和 **Windows 10 / 11（64 位）**，不用自己配 Python 环境。

1. 退出游戏，下载并完整解压 [Windows 安装包](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/download/v1.0.0/Buckshot-Roulette-AI-Advisor-Windows-x64.zip)。
2. 双击 `恶魔轮盘助手.exe`，确认游戏目录，点右下角的「安装助手」。压缩包里的 `先看这里-安装教程.html` 有详细步骤。
3. 从 Steam 启动游戏，进入**单人无尽模式**。轮到你行动时，看左上角的建议。

请保留 `恶魔轮盘助手.exe`。需要卸载时，先退出游戏，再打开同一个安装器，确认游戏目录后点「卸载助手」。

## 选哪个模式？

**无脑先按 F7 就行。** 每次启动默认是 F6，进游戏后按一下 F7。我实战打了几个小时，绝大多数时候几乎都是秒出建议。等得最久的那次大概 **20 秒**，也就碰到过这么一次。

| 按键 | 模式 | 它怎么做决定 |
| --- | --- | --- |
| F5 | 纯 A | 纯强化学习模型，不开搜索，直接给建议。 |
| F6 | 64 节点搜索（默认） | 给模型配个小功率版求解器，常规搜索最多展开 64 个决策节点。 |
| F7 | 全仓遍历 | 求解器火力全开，把当前这一仓可能发生的情况都算一遍。打到换弹，就交给模型估值。 |

按 **F8** 显示或隐藏提示，按 **F9** 切换详细和精简显示。

遇到问题或看不懂某一步建议？欢迎[到 Issues 反馈](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/issues)，写上版本、所用模式和当时的操作，能附上那一回合的截图就更好了。

## 谁做的

我负责设计实验、训练和评估模型、进游戏实测。代码全是 OpenAI Codex 写的。

要是它帮你赢了庄家，顺手给颗小星星呗。⭐
