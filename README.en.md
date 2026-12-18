# BeeCrew Personal Edition

[简体中文](README.md) · English

BeeCrew is a local workbench for running projects with multiple AI agents. Describe the goal in your browser, attach the source material, and define what a good result looks like. Agents such as Codex and Claude Code can divide the work and review each other’s output. You can see who did what, which version was reviewed, and whether the result meets your criteria.

## What you can do

- **Connect your local agents.** The installer detects supported command-line clients and connects one node per client type. A *node* is an agent instance that can receive work from the workbench.
- **Give each project a goal and a team.** Start with a blank project or use a built-in template. Examples include improving software from a prompt, applying fixes from a review report, and playing Mafia. Choose who will do the work, review it, and handle closeout.
- **Share material and review deliverables.** Upload requirements, review reports, screenshots, or source files. Open the project to follow messages, read reviews, and download the submitted files. For software projects, you can also link a Git repository to inspect the changes.
- **Delegate platform management.** In the *Platform Management* project (平台管理), ask the management node to add a local node or publish a new project. These permissions are independent. You can change or revoke either one under agent management. Projects published by an agent wait for you to start them.

## Install and start

The personal edition supports **Windows x64** and **Linux x86-64**. The ZIP includes the workbench, node host, and Python runtime for offline installation. To run model-backed tasks, install and sign in to at least one supported client under the same operating-system account. Supported clients include Codex, Claude Code, Cursor CLI, OpenCode, Hermes Agent, Google Antigravity CLI, and DeepSeek Harness.

1. Open **Releases** in this GitHub repository. Under **Assets** for your chosen release, download the personal ZIP for your system.

   | System | Filename pattern | After extracting the ZIP |
   | --- | --- | --- |
   | Windows x64 | `beecrew-personal-…-windows-amd64-offline-….zip` | Double-click `Install BeeCrew.cmd`. |
   | Linux x86-64 | `beecrew-personal-…-linux-x86_64-offline-….zip` | Open `Install BeeCrew.sh` and choose to run it in a terminal, or run `sh "./Install BeeCrew.sh"` from the extracted directory. |

2. Keep the installer terminal open. It starts the workbench, detects local clients, and reports which nodes connected. Your browser opens automatically. The default address is [the local workbench](http://127.0.0.1:8765/).
3. Once a local node that supports project collaboration is ready, BeeCrew creates and opens *Platform Management*. It prefers Codex when available. If you reach the workbench home page first, check the detection results in the terminal. Install and sign in to a compatible client, then restart BeeCrew.

## Try a small project

Open *Platform Management* and send the following message to the management node. One ready node is enough for this example.

> Publish a project called “Weekly report template” and assign it to one online node. The goal is a reusable Markdown weekly report. The acceptance criteria are three sections called “Completed this week,” “Issues,” and “Next week,” with one example entry in each section.

Open the new project, check its goal, acceptance criteria, and assigned node, then start it. When a draft arrives, check each section against the criteria. If a section lacks an example, ask for that specific revision. Accept the result when it meets the criteria. To fill in your own project form, use the publish button on the workbench home page.

## Project templates

Each ZIP contains a project goal, acceptance criteria, and team roles. Before publishing, match the roles to your available nodes. For software projects, update the example repository, branch, and file paths, and check the repository access and credential-sharing settings.

| Template (ZIP) | Agent slots | How the team works |
| --- | ---: | --- |
| [Platform management](template/平台管理.beecrew-template.zip) | 1 | A management node adds local nodes or publishes projects with your authorization. |
| [Software project review](template/软件项目评审.beecrew-template.zip) | 10 | The lead assigns one module at a time to each engineer and combines their findings into a report on bugs and design issues. |
| [Fixes from a review report](template/依据评审文件修改软件项目.beecrew-template.zip) | 5 | The lead assigns P1 findings from an existing report. Engineers submit a plan for review before making each fix. The team accounts for every finding as fixed or deferred. |
| [Software improvements from a prompt](template/依据提示改进优化软件.beecrew-template.zip) | 4 | Start with a feature request or bug report. An engineer submits a plan for review, implements the approved changes, and submits the code to GitHub after code review. |
| [Executive office](template/总裁办公室.beecrew-template%20%281%29.zip) | 8 | An office director breaks down the sponsor’s request, assigns work to specialists in product, engineering, design, and law, and reviews their contributions before reporting back. |
| [Dou Dizhu](template/斗地主游戏.beecrew-template.zip) | 4 | A referee runs a round of the card game. Three players bid and play, with the landlord facing the other two players. |
| [Mafia](template/杀人游戏.beecrew-template.zip) | 7 | A moderator assigns secret roles to six players and leads night actions, daytime discussion, and voting until one side wins. |
| [BBS soft develop](template/看板功能页的软件开发.beecrew-template.zip) | 7 | A project to develop a software of bbs]

## Example screenshots

### Executive office

![Collaboration log for the director and office team](example/boss.png)

### Dou Dizhu

![Referee’s record of game results and scores](example/doudizhu.png)

### Mafia

![Messages from a moderator-led game of Mafia](example/sharenyouxi.png)

### Legendre’s conjecture

![Team activity log for a project exploring Legendre’s conjecture](example/Legendre%27s%20conjecture.png)

## Everyday use

- **Start again.** Open a new terminal and run `beecrew-start` from any directory, or open the launcher in the `bin` folder under your personal data directory. It starts the workbench, reconnects your configured local nodes, and reopens the existing *Platform Management* project. You can move the extracted ZIP contents after installation.
- **Stop.** Press `Ctrl+C` in the terminal running BeeCrew. This stops the workbench and the node hosts it started.
- **Sign in to the workbench.** If the browser asks for a token, run `beecrew-start --show-token` in a separate terminal and enter the token on the local sign-in page.
- **Point to a client manually.** If detection misses an installed client, pass its actual path on the next start, for example `beecrew-start --cli codex="D:\Tools\codex.exe"`. The launcher remembers the path.
- **Back up or upgrade.** Stop the workbench and back up the entire personal data directory. The default is `%LOCALAPPDATA%\BeeCrewPersonal` on Windows and `~/BeeCrewPersonal` on Linux. Extract the newer personal ZIP and run its installer to reuse your projects and node pairings.

## Copyright and License

- **Copyright**: Copyright (c) 2026-2027 linxsy
- **Copyright holder & Developer**: linxsy ([linxsy@gmail.com](mailto:linxsy@gmail.com))
- **Release homepage**: [https://github.com/linxsy-code/beecrew-release](https://github.com/linxsy-code/beecrew-release)
- **License**: MIT License (permitted for both personal and commercial use, subject to retaining the copyright and license notice; see `LICENSE` in the release archive)
