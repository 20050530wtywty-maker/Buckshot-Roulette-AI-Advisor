# Install Buckshot Roulette AI Advisor

[Project home](../README.md) · [简体中文](guide.zh-CN.md)

You'll need the Steam edition of *Buckshot Roulette* on 64-bit Windows 10 or 11. The advisor runs offline in single-player **Double or Nothing**.

## Setup

**Coming from v1.0.0?** Close the game and uninstall the Chinese build with its original installer first. Click the button in the bottom left.

1. Close the game. Right-click the [Windows ZIP](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/download/v1.1.0/Buckshot-Roulette-AI-Advisor-Windows-x64.zip) and choose **Extract All**.
2. Open **Setup.exe**. Check the game folder. If it's missing, click **Browse** and select `Buckshot Roulette.exe`.
3. Click **Install**. Once it's done, close the installer and launch the game through Steam.
4. Start **Double or Nothing**. On your first turn, look for **64 nodes** and a suggested move in the top left.

![English installer showing Browse beside the game folder and Install at the bottom right](installer-en.png)

*Your game folder may differ. Check the path, then click Install at the bottom right.*

Keep `Setup.exe` for repairs and removal. To find the game in Steam, right-click its title and choose **Manage → Browse local files**. Open `Buckshot Roulette_windows` if present.

## Playing

**Try F7 first.** The advisor starts in F6 each time. Make one move, wait for the animation to finish, then check the next suggestion.

| Key | Action |
| --- | --- |
| F5 | Model only. Get a move without searching. |
| F6 | 64-node search. This is the default. |
| F7 | Full search. Plan through the current load of shells and let the model evaluate reloads. |
| F8 | Show or hide the overlay. |
| F9 | Toggle compact and detailed views. |

Press **F6** or **F5** to cancel a long search. On some laptops, hold **Fn** while pressing a function key.

## Reading the overlay

- **Live shell 75%** means the current shell has a 75% chance of being live. It says nothing about your odds of winning.
- **Use Adrenaline** followed by **Steal Handsaw** means to use Adrenaline first, then pick the Dealer's Handsaw. The second line stays on screen while you choose the item.
- **Snapshot** means the solver is using only the current position.

## Troubleshooting

<details>
<summary>No tips on my turn</summary>

Wait for the deal and reload to finish. Press **F8** to check whether the overlay is hidden. Tips only appear on your turn in Double or Nothing. If you still see nothing, close the game, reopen **Setup.exe**, check the game folder and click **Check and repair**.

</details>

<details>
<summary>Solver error or missing history</summary>

For **Solver error**, press the active mode key to retry, or press **F5** for an immediate suggestion. Complex positions can reach the solver's 1 GiB memory limit. This message alone doesn’t tell you why the search failed.

For **Missing history** or **Shell count out of sync**, wait for the next deal or reload.

</details>

<details>
<summary>Another build is installed</summary>

Use the installer that came with that build to uninstall it. Keep `override.cfg` intact. Other mods may share it. If setup cannot write to the game folder, close the game and other mod managers, then check the folder permissions.

</details>

<details>
<summary>Windows shows an unknown publisher</summary>

The installer is unsigned. Download it from the project’s release page. Compare the SHA-256 of the extracted `Setup.exe` with the value below and keep Windows security enabled.

</details>

<details>
<summary>What changes on my PC?</summary>

Setup adds a `TurnAdvisor` folder and an autoload entry in `override.cfg`. Keep `install.dat` and the backup file `override.cfg.before-TurnAdvisor-share.bak`, which may have a number at the end.

The installer uses .NET Framework 4.x. F6 and F7 run `solver.exe` locally and exchange public game state and suggestions through your Windows account’s temporary folder. The solver closes after inactivity or when you leave single-player mode.

</details>

## Uninstall

Close the game. Run this version of **Setup.exe**, check the game folder and click **Uninstall**. Confirm to remove the advisor. Your other mods and configuration backups stay in place.

## Setup.exe SHA-256

```text
F67435052B37B09383380ABC3CC19148AB429A77D85C96E748404BBC67091B6A
```
