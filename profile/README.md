<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/volee-org/.github/main/profile/assets/wordmark-bird-dark.svg">
  <img alt="volee" src="https://raw.githubusercontent.com/volee-org/.github/main/profile/assets/wordmark-bird-light.svg" width="360">
</picture>

**The control tower for your Claude Code agents, in your terminal: see who needs you, answer, read their work and merge it. In beta.**

[Repository](https://github.com/volee-org/volee) ·
[Documentation](https://volee-org.github.io/volee/start/what-volee-is/) ·
[Documentation en français](https://volee-org.github.io/volee/fr/start/what-volee-is/) ·
[Changelog](https://github.com/volee-org/volee/blob/main/CHANGELOG.md) ·
[Discussions](https://github.com/volee-org/volee/discussions) ·
[Contributing](https://github.com/volee-org/volee/blob/main/CONTRIBUTING.md)

</div>

<div align="center">

<img alt="volee in a terminal: a tree of agents, each on a card. The selection goes up to the card above, then down again to an agent in red that waits for a permission. M opens Messages on its request, and Escape goes back to the tree." src="https://raw.githubusercontent.com/volee-org/.github/main/profile/assets/look-around.gif" width="620">

<sub><code>volee demo</code>, in a terminal. Its agents are invented.</sub>

</div>

One coding agent is easy to follow. With four, in three projects, you go from terminal to
terminal. volee puts them on one screen, in your terminal, and answers three questions at
any time:

- **Who is waiting for me?** By name, and since when. You answer from there, or in the
  conversation of the agent, and your silence is never a yes.
- **What is finished?** With what was asked, what the agent says it did, and what changed.
  You read it before you merge it.
- **Who is working on what?** And for whom.

## One work, from a sentence to a merge

<img alt="One work in volee, in seven steps. A sentence is typed in the window new mission, which shows the command it will run, and the agent starts. Its card says what it is doing. It asks to run npm test, and Allow, this time only is sent. Its work is finished: To review says what was asked, what the agent says it did and what volee checked. The change is read file by file. A remark is written on a line and sent as one fix request. The agent corrects, and the work is merged into main." src="https://raw.githubusercontent.com/volee-org/.github/main/profile/assets/story.en.gif" width="854">

<sub>volee 0.34.0, in an invented project. The agent is played from a script: no AI model ran. The band above the screen is not part of volee.</sub>

1. **Launch a work**: `space`, `a`, `w`, then your sentence.
2. **The agent works**: its card says what it is doing.
3. **It asks, you answer**: `M`.
4. **Its work is finished**: `R` opens To review.
5. **Read the change**: `d`.
6. **Write a remark on a line**: `c`.
7. **It corrects, you merge**: `m`, `m` and `y`.

Supported agent today: [Claude Code](https://code.claude.com), on macOS and Linux.
[Try the demo in your browser](https://volee-org.github.io/volee/#demo), with nothing to install.

> [!NOTE]
> **volee is in beta.** It is used for real every day, but nothing is final.
> Screens, keys, settings and commands may change from one version to the next.
> There are defects, and each version says its known limits in the
> [CHANGELOG](https://github.com/volee-org/volee/blob/main/CHANGELOG.md).
>
> Keep your work in git, read before you merge, read the CHANGELOG before an
> update, and [say what breaks](https://github.com/volee-org/volee/issues).

volee is free software, written in Rust, dual-licensed under MIT and Apache-2.0.
