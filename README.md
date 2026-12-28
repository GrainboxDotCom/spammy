# Spammy

Run several coding agents at once and answer them all from one browser tab. Spammy starts and runs your Claude Code, Codex and OpenCode sessions, shows on one page which ones are waiting on you, and lets you answer, message and stop them there.

![Spammy's Sessions page: sessions grouped by project on the left, and on the right a Claude Code session asking how customers should pick a collection time, with options to choose from](images/session.png)

- **Questions and permission prompts come to the page.** Answer there or in the terminal: the first answer wins, and the other side clears.
- **All its sessions in one list**, grouped by project, with what each one is doing. Open one to read its conversation and reply.
- **Sessions keep running when you close the tab.** They run in tmux on your machine, and `spammy attach` opens one in your terminal.
- **It runs on your own machine.** The page is on `localhost` and needs a token, and other machines can't open it unless you turn that on.

## Requirements

- Linux, Windows with WSL, or Windows itself. There is no macOS version.
- Node 18 or later.
- At least one of [Claude Code](https://code.claude.com/docs/en/setup), Codex or OpenCode.
- On Linux and WSL: tmux and systemd. On WSL, turn systemd on with `systemd=true` under `[boot]` in `/etc/wsl.conf`.
- On Windows: Git for Windows, and [psmux](https://github.com/psmux/psmux) 3.4 or later.

## Install

```bash
npm i -g @grainboxlimited/spammy
spammy setup
spammy open
```

`spammy open` prints the page's address and the token to enter there.

Sign in to your agent once in a terminal (run `claude`, `codex` or `opencode`), then start a session with **New** on the page. Spammy shows the sessions it starts, not ones you started yourself in another terminal.

If `npm i -g` fails with `EACCES` on Linux or WSL, run `npm config set prefix ~/.local` once and try again. On Windows, `spammy setup` asks for permission and for your Windows password, because Spammy runs as a Windows service signed in as you. Windows keeps the password; Spammy doesn't save it.

The [npm page](https://www.npmjs.com/package/@grainboxlimited/spammy) covers settings, updating, HTTPS and opening the page from other machines.

## Analytics

Spammy sends anonymous usage and error reports. To turn them off:

```bash
spammy analytics off
```

## Report a problem or ask for a feature

[Open an issue](https://github.com/GrainboxDotCom/spammy/issues/new/choose). Issues are public, so leave out tokens, session content and private code. You can also email [spammy@grainbox.com](mailto:spammy@grainbox.com).

Report a security problem privately: see [SECURITY.md](SECURITY.md).

## Source code and licence

Spammy is free to use, but it isn't open source. This repository is for issues and information, and doesn't contain the source code. The licence is in the `LICENSE` file of the npm package.

Spammy is made by [Grainbox](https://www.grainbox.com). It isn't affiliated with Anthropic, OpenAI or OpenCode.
