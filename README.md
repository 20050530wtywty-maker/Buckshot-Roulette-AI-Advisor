# Buckshot Roulette AI Advisor

[Download for Windows](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/latest/download/Buckshot-Roulette-AI-Advisor-Windows-x64.zip) · [Setup guide](docs/guide.md) · [简体中文](README.zh-CN.md)

Get a suggested move each turn in **Double or Nothing**, the single-player endless mode in *Buckshot Roulette*. The advisor runs offline and uses the same clues you get. No peeking at the shell order, the next deal, or the Dealer’s private information.

I took a half-finished build for a spin and made it past **$80 billion** on my first run. Then I went for $160 billion and got smoked. 😋

Good enough for v1.0.0, I figured.

**v1.1.0** adds an English installer and in-game tips. The [Chinese build](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/tag/v1.0.0) is still available.

![The English 64-node overlay recommends “Shoot the Dealer” with a 50% chance of a live shell](docs/advisor-en.png)

<details>
<summary>The moment I should’ve cashed out</summary>

![The game shows $163,347,169,280 at stake after choosing to double](https://github.com/user-attachments/assets/5cc5d5b2-2200-4661-9dea-85cee84618e5)

</details>

## Getting started

You’ll need the Steam version of the game and 64-bit Windows 10 or 11. No Python setup required. If you have v1.0.0 installed, remove it with its original installer first.

1. Close the game and extract the [Windows ZIP](https://github.com/20050530wtywty-maker/Buckshot-Roulette-AI-Advisor/releases/latest/download/Buckshot-Roulette-AI-Advisor-Windows-x64.zip).
2. Run **Setup.exe**, check the game folder and click **Install**.
3. Launch the game through Steam and start **Double or Nothing**. On your turn, look in the upper left for a suggested move.

## Which mode should I use?

**I’d go straight to F7.** It starts in F6 by default, so hit F7 once per session. I played for a few hours and got most suggestions almost instantly. The longest wait was about 20 seconds.

| Key | Mode | How it picks a move |
| --- | --- | --- |
| F5 | Model only | The reinforcement learning model picks a move without searching ahead. |
| F6 | 64-node search (default) | The solver explores up to 64 decision nodes in a regular search. |
| F7 | Full search | The solver works through the current load of shells. If the game reaches a reload, the model estimates your chances from there. |

Press **F8** to toggle the overlay or **F9** to switch between compact and detailed views.

## Credits

I designed the experiments, trained and evaluated the model, and tested it in-game. OpenAI Codex wrote all the code.

If it helped you beat the Dealer, toss me a star. ⭐
