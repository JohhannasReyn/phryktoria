# Phryktoria

A handheld compass, GPS and LoRa messenger, built from scratch in C++.

The name comes from the *phryktoria*, the chain of hilltop fire beacons the ancient Greeks used to pass messages over long distances. Ours does the same thing with radio.

Connor, this is the home for everything we do together: the plan, the weekly lessons and your code.

## Getting the repo

1. Install [Git for Windows](https://git-scm.com/downloads/win). The default options are fine.
2. Open **Git Bash** or PowerShell and tell Git who you are. You only do this once per computer:

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

   This repo is public and your email is stored in every commit. If you'd rather keep it private, turn on "Keep my email addresses private" in your GitHub email settings and use the `noreply` address it gives you.

3. Go to the folder where you keep your projects and clone the repo:

   ```bash
   git clone https://github.com/JohhannasReyn/phryktoria.git
   cd phryktoria
   ```

Before each session, get the latest lesson:

```bash
git switch main
git pull
```

## Where to find things

| Looking for | Go to |
|---|---|
| The full 20-week plan | [docs/ROADMAP.md](docs/ROADMAP.md) |
| The lessons | [docs/lessons/](docs/lessons/) |
| PDFs to read offline | [literature/](literature/) |
| Your code | `projects/`, one folder per week (you'll create this in Week 1) |

### Lessons

| Week | Topic |
|---|---|
| 1 | [Windows toolchain and first build](docs/lessons/week-01-toolchain.md) |

I'll add each lesson here as we get to it.

## How each week works

1. Pull the latest changes and read the lesson before we meet.
2. Do the "Before the session" items. They're short, and they save us from spending the hour on installs.
3. We work through the exercise together.
4. Finish the assignment, and write down anything that confused you. Those notes are usually the best place to start the next session.

## Saving your work

Keep each week on its own branch so `main` stays clean:

```bash
git switch -c connor/week-01
# ...write some code...
git status
git add projects/week-01-hello
git commit -m "Print a message over serial"
git push -u origin connor/week-01
```

When you're ready for me to look at it, open the repo on GitHub, click **Compare & pull request**, and describe what you did and what gave you trouble. I'll review it, and once I approve it we'll merge it into `main`.

Anyone can clone the repo, but pushing needs an invite. Send me your GitHub username and accept the invitation when it arrives. Until then, commit locally and push later.

## Reference links

**Git**
- [GitHub's Git cheat sheet](https://training.github.com/downloads/github-git-cheat-sheet/): keep this one open
- [GitHub training manual](https://githubtraining.github.io/training-manual/): longer, with exercises

Both are also in [literature/](literature/) as PDFs: the [cheat sheet](literature/GitHub%20Git%20Cheat%20Sheet%20-%20GitHub%20Cheatsheets.pdf) and the [training book](literature/GitHub%20Training%20Book.pdf). They're made by GitHub and shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**C++**
- [LearnCpp](https://www.learncpp.com/): the best free place to look up a concept
- [HackerRank C++](https://www.hackerrank.com/domains/cpp): weekly practice problems

**Hardware**
- [PlatformIO for VS Code](https://docs.platformio.org/en/latest/integration/ide/vscode.html)
- [Arduino language reference](https://docs.arduino.cc/language-reference/)
- [Arduino Uno R3 pinout and datasheet](https://docs.arduino.cc/hardware/uno-rev3/)
- [Tinkercad Circuits](https://www.tinkercad.com/circuits): the simulator we use in Weeks 2-5

## Stuck?

Copy the exact error message, note what you did just before it, and send me both.
