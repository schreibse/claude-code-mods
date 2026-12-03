# claude-code-mods

Personal Claude Code mods: plugins of function hooks that restyle the transcript, add rows around
the prompt and react to tool calls. Built and used on Claude Code 2.1.287+, Linux.

## Mods

| Mod | What it does | Commands | Needs |
|---|---|---|---|
| [quiet-bash](quiet-bash/) | One-line tool rows (`✓ <description>`, red `✗ exit N` on failure, `+N −M` on edits, duration for calls ≥10 s). Hides every tool's result block (Bash output, Edit diffs, WebFetch, MCP and Agent results; interactive tools, SendUserFile and image Reads keep theirs), finished read-only rows (Read/Grep/Glob, and calls the engine ran read-only like `ls` or `git status`, and every Claude in Chrome step but `navigate`), collapsed tool groups unless one failed, and timed-out GitLab pipeline-wait notices. A row or group home-watch tagged is drawn in full, so its tag shows. Inline PNG thumbnails under rows that read, sent or wrote a PNG (at most 3 written ones per call), relative paths included; a group holding a thumbnail stays open, even under `/quiet` | `/quiet` brings it all back; `/thumb [big] <path>` shows a PNG (relative to the session's directory) as `thumb #N: <path>` | ImageMagick (`magick`) for thumbnails; a terminal with kitty graphics (see [herdr](#herdr-images-and-links)) |
| [quiet-spinner](quiet-spinner/) | Plain spinner words (`thinking`, `writing`, `running`, `waiting`, `preparing`) and `Took 1m 4s` instead of the whimsical ones | – | – |
| [usage-percent](usage-percent/) | Row under the prompt: `ctx ▰▱▱▱ 34% \| 5h ▰▰▱▱ 41% \| wk ▰▰▰▱ 86% \| fable ▰▰▱▱ 28%` (four-cell bars; the fourth is the plan's model-scoped week, from the usage endpoint with the session's login) and `resets 1d5h` a gap after them for the weekly reset, yellow from 80 %, red from 95 %. Memory (`claude.slice` usage as a ten-cell bar of its limit + `app.slice` pressure, yellow from 20 %, red from 50 %) is sampled every 10 s and drawn by TamaGoxtix's band. In Nx repos also, on the right, the session's own `nx serve` projects (`▶ admin api`; a bare `nx serve` or `run-many -t serve` shows `▶ serve`) and the branch's pipeline (`ci ⏳ test`, `⏸` when it waits on a manual job or an approval; none for Azure remotes). The `pipeline` option turns the pipeline off, e.g. with issue-line, which shows each session's own MR pipeline | – | `gh` / `glab` logged in for the pipeline; systemd `claude.slice` for memory |
| [reminder-log](reminder-log/) | Tallies the reminders Claude Code injects for the model, per session; drops the token counter and repeated commit attribution blocks (sent again after a compaction) | `/reminders` prints the tally of the last 30 days | – |
| [mr-banner](mr-banner/) | Colored card with a link under each MR/PR created, merged, approved or reviewed | – | GitLab MCP server named `gitlab`, or `glab` / `gh` |
| [coderabbit-band](coderabbit-band/) | Band above the prompt with the open CodeRabbit threads (by severity) and nitpicks of the current branch's GitLab MR, with a link. Shows only when something is open | `/coderabbit` hides it until the counts change | `glab` logged in; GitLab remote |
| [redact](redact/) | Secrets in prompts and tool output reach the model as `‹secret:…›` tokens; only Write/Edit turn them back into the real value. See [redact](#redact-secrets-as-tokens) | – | `betterleaks` on `PATH` |
| [mem-guard](mem-guard/) | Bash commands that run Node tools go into a memory-capped `claude-cmd.slice` scope, unless Claude Code's sandbox is on. Refused, with the fix in the message: `nx affected`/`run-many` without `--parallel=1`, a pnpm script that has a `:lite` twin, jest without a worker cap (`--maxWorkers=N`, `-w N` or `--runInBand`; a percentage doesn't count), `pkill -f`/`pgrep -f` with an unbracketed pattern, `ci:local`, heavy runs and dev-server starts while the slice is above 75 % or under pressure, a third heavy command or a third dev server at once, and writes by a `check-runner` subagent. See [mem-guard](#mem-guard-memory-rules-for-bash) | – | Linux with systemd: a user `claude-cmd.slice`, `ps`; see [mem-guard](#mem-guard-memory-rules-for-bash) |
| [handover](handover/) | Skill plus mod: the `handover` skill hands a one-sentence handover for a cold session to the mod's `HandoverSave` tool, which keeps it per session (no file; `HandoverList` gives Claude the band's numbering), so parallel sessions in one repo never overwrite each other. A band above the prompt shows it; after `/clear` that session's sentence waits in the prompt (Tab takes it) and the next prompt spends it. A new terminal suggests nothing but lists the open sentences of the repo it started in (newest first, 14 days); a sentence belongs to the repo of the file its session wrote last, else to the folder the session started in | `/handover-copy` copies it and hides the band; `/handover-pick` lists, `/handover-pick N` puts one in the prompt, `/handover-pick drop N` removes it; a sentence pasted by hand leaves the list too | – |
| [stack-down](stack-down/) | On `/clear` and exit (also logout, a finished `-p` run, SIGINT/SIGTERM/SIGHUP), stops what the session left running in its repo: the `nx` processes it started (with their workers), and the repo's Docker Compose projects (`compose down`, volumes kept) unless another Claude session works in the same repo. Only for a session at a repo's top level (`git rev-parse --show-toplevel`); one started above the repos, such as `~/Dev`, stops nothing | – | `docker compose`, `git` |
| [review-walk](review-walk/) | Skill plus mod: `/review-walk` takes the findings of the reviews already run in the conversation (`/code-review`, a repo's own review skill, CodeRabbit threads, MR comments), merges and ranks them, and asks fix / issue / skip one finding at a time; fixes wait until every finding is decided. The mod puts `Finding N/M`, a progress bar and the decisions so far over each question, and a band above the prompt between them, gone once every finding is decided. Decisions you authorised up front ("apply every Fix") are recorded through its `ReviewWalkDecide` tool instead of a question. The walk starts only after the skill runs, so a review on its own draws no band | `/review-walk` | **A review run first**: it walks findings, it never reviews. Any review skill or source works |
| [tamagoxtix](tamagoxtix/) | Third line beside the monster, idle and while Claude works: usage-percent's memory bar. A fork of [fabandrade88/tamagoxtix](https://github.com/fabandrade88/tamagoxtix) (MIT): a pixel monster in place of the spinner that acts out what Claude does, a band above the prompt between turns, cheer scenes while you type, twelve palettes, an optional powerline status line. The fork drops the band's usage column and repo column (repo-line shows repo and branch), the spinner's token line (usage-percent has the limits), pads the effects column so the text beside the monster stays put, adds `/tamagoxtix animate off` for still scenes, and puts the other mods' bands under the monster's caption instead of replacing them. With quiet-spinner the monster's line shows the plain word when quiet-spinner sits outer in the chain, else the whimsical one. The herdr half is [herdr-tamagoxtix](herdr-tamagoxtix/) (sidebar faces, a usage popup, a tab-bar status area) | `/tamagoxtix help`, `… pet on\|off` hides the band, `… palette <name>`, `… statusline on\|off` (writes `statusLine` into `settings.json`, backup kept), `… theme on\|off`, `… reroll` | Node.js 18+, a Nerd Font (or `/tamagoxtix icons plain`); `git` for the status line |
| [task-meter](task-meter/) | Band above the prompt with one row per running task: background shells, foreground shells after 5 s, subagents (their shells as `└` child rows, tool count `⚒ N`), workflows, monitors. Per row a ten-cell bar (filled where the output shows `[N/M]`, a percentage or an nx task count, else one cell walking), the process tree's memory (yellow from 2 GB, red from 4 GB) and the running time, in aligned columns. Rows end with the task | – | Linux: `ps`, `/proc/<pid>/fd`, `tail` |
| [repo-line](repo-line/) | A line right above the prompt: the repository's name as a badge on the repository's own colour (a golden-angle hue per new repository, kept in the store), the branch (`@abc1234` when detached) and `(wt: name)` in a linked worktree, so a prompt does not go to the wrong session. `/repo-line color <hue|#rrggbb>` overrides, `color reset` drops it | `/repo-line` | git |
| [issue-line](issue-line/) | The GitLab issue and MR each session works on, at the right end of the hint line under the prompt: `issue #1234 <title…> · mr !5678 · ci ✓ · threads 💬 2`, in usage-percent's look (dim labels; green `✓`, yellow open threads, red `✗`/`closed`). The issue number and title are one link, the MR another; the title is cut to fit one row. A session's issue is a `/issue-line` pin, else the first issue or MR its prompts name (`#1234`, `!1234`, `issue 1234`, an `/-/issues/`, `/-/work_items/` or `/-/merge_requests/` link, also of another project or host; a bare `#1234` only at the prompt's start or after an issue word such as `issue`, `fixes`, `closes`, `see`, `on`, `for`; after `on`, `for` or at the start not a three-digit one, which may be a colour), else the branch of the folder its shell commands work in (the last absolute `cd <dir>` or `git -C <dir>`; a relative `cd` and a subagent's commands are ignored), so parallel sessions in linked worktrees each show their own; a resumed session reads both from its transcript. Of the issue's MRs it shows the one on that branch, else the only open one on an `<issue>-…` branch (of all linked ones when none is named so); with several open it shows ` · 2 open mrs`. The MR number is left out when Claude Code's hint line already names it | `/issue-line` fetches again; `/issue-line 1234`, `!1234` or a link pins; `/issue-line auto` drops the pin | `glab` logged in; a GitLab remote; branches named `<issue>-…` for the branch fallback; `python3` to read a resumed session's transcript |
| [needs-you](needs-you/) | Asks that wait on you stand out. Adds a system-prompt section: yes/no approvals and choices go through AskUserQuestion; anything else Claude waits on you for goes on its own line `⏸ Needs you: …`. Those lines are drawn bold in the theme's warning colour (as plain text: links and code spans inside them are not formatted), pinned in a band above the prompt until your next message (or **Clear**), and in herdr shown as a `⏸` in the session's sidebar row; a `?` there while an AskUserQuestion picker is open. See [herdr](#herdr-images-and-links) for the sidebar row | – | herdr ≥ 0.9.5 for the sidebar icons, with `{ token = "$ask" }` and `{ token = "$pick" }` in `ui.sidebar.agents.rows` |
| [ask-guard](ask-guard/) | When a reply asks a yes/no question in prose (`shall I…?`, `want me to…?`, `ok to push…?`, `should I…?` and similar), a Stop hook sends Claude back to ask it with AskUserQuestion, once per reply. Skips code blocks, `>` quotes, quoted text and `⏸ Needs you` lines; a hook that fails lets the reply through | – | – |
| [pii-guard](pii-guard/) | Asks before a tool call would send your personal data off the machine: WebFetch, WebSearch, every MCP tool (Claude in Chrome form fills included) and network Bash commands (`curl`, `wget`, `urllib`, `requests`, `gh`, `git push` …) whose input holds one of your identifiers, plain or URL-encoded, case-insensitive. Calls only to localhost pass. Born from a session that put the user's email into a third-party API's User-Agent because the API's policy asked for contact details. Does not see inside script files a command runs | – | `pluginConfigs["pii-guard@<marketplace>"].options.identifiers` in `~/.claude/settings.json` (or `/plugin configure`): comma-separated emails and names (empty = off). The key carries the marketplace: a value under plain `pii-guard` is not read |
| [typescript-lsp-capped](typescript-lsp-capped/) | The official `typescript-lsp` server with tsserver's V8 heap capped at 1536 MB (`initializationOptions.maxTsServerMemory`), so the language server is limited to that heap size instead of Node's default | – | `typescript-language-server` on `PATH`; `"typescript-lsp@claude-plugins-official": false` in `enabledPlugins`, or both serve `.ts` |
| [home-watch](home-watch/) | Shows when Claude reaches into your home folder outside your work folder (option `root`, default `~/Dev`). Under each such tool call: `⌂ BLOCKED <path> · <reason>` in the theme's error colour, `⌂ ASKS YOU` while your permission dialog is open and then `ASKED YOU · approved` or `· declined` in its warning colour, or a dim `⌂ allowed <path>`. Above the prompt, the session's tally and the last call (`⌂ home 1 blocked · 2 asked · 1 allowed / last: ~/.bashrc (declined)`), reset by `/clear`. Blocked and asked come from the engine's own permission verdict; paths from the file tools' inputs and from Bash words (`~`, `$HOME`, absolute, `../`, leading `cd`s, `$(…)`, `bash -c` scripts). Not seen: paths a script or program builds at run time, relative words after a `cd` that is not chained by `&&`/`;`. A grep pattern that looks like a path counts. Install it **last**: as the innermost mod it reads the engine's verdict, not another mod's; quiet-bash hands it the rows it tagged | – | `pluginConfigs["home-watch@<marketplace>"].options.root` in `~/.claude/settings.json` (or `/plugin configure`); most useful with `permissions.blockReadsOutsideWorkingDirectories` |

The model sees exactly what it would without them: the mods change what is drawn, except
reminder-log, which drops two kinds of injected reminders, redact, which hides secrets, mem-guard,
which runs Node commands inside a systemd scope and refuses some with a `mem-guard: …` error, and
stack-down, which stops the session's own servers and, when no other session is in the repo, its Compose stacks when the session ends.

Five mods call out on their own:

- **mr-banner**, when a GitLab MCP note or approval answers without the MR's link, calls
  `get_merge_request` on the `gitlab` MCP server for the link and title. `gh`/`glab` commands
  cost nothing extra.
- **coderabbit-band** polls `glab` for GitLab `origin` remotes: a 60 s timer checks the branch,
  and a fetch (`glab mr view` plus all pages of the MR's discussions) runs every minute for
  15 min after a `git push`, every 5 min while the band shows something, every 15 min otherwise,
  and once 5 s after a thread is resolved.
- **tamagoxtix** runs `node` on its usage script at session start and after each turn, and
  contacts no host.
  The mod's own [README](tamagoxtix/README.md) lists every call.
- **issue-line** runs one `glab api graphql` call (issue, its MRs, their head pipeline and thread counts) at
  session start, every 2 min, and after a Bash command that runs `git`, `glab` or `cd`, or a `gitlab` MCP call.
- **usage-percent**, in Nx repos, polls every 10 s: `ps` and `pwdx` for `nx serve` processes, and
  `docker inspect` once per container a server runs in, to read its compose project directory.
  The pipeline (`gh run list` / `glab ci get`) is fetched when HEAD moves, 15 s after a `git push`,
  every minute while it runs and every 5 min otherwise.

## Install

**From the marketplace** (gets updates; herdr-link-toast is not in it):

```sh
claude plugin marketplace add schreibse/claude-code-mods
claude plugin install quiet-bash@schreibse-mods   # per mod
```

Then turn on updates: `/plugin` → Marketplaces → `schreibse-mods` → Enable auto-update. See
[Updates](#updates).

**From a clone**, to adapt a mod or work on it. Claude Code loads every plugin folder under
`~/.claude/skills/` at session start. Don't install the same mod from the marketplace too: the
installed copy silently replaces the folder.

- **Empty `~/.claude/skills`:** clone straight into it:
  ```sh
  git clone https://github.com/schreibse/claude-code-mods ~/.claude/skills
  ```
- **Existing skills there:** clone elsewhere and link the mods you want:
  ```sh
  git clone https://github.com/schreibse/claude-code-mods ~/src/claude-code-mods
  ln -s ~/src/claude-code-mods/quiet-bash ~/.claude/skills/quiet-bash   # per mod
  ```

New sessions pick them up; a running one needs `/exit` and `claude --continue`.

**Leave a mod out:** `claude plugin uninstall <mod>@schreibse-mods`, or delete or unlink its
folder. **Try one for a single session:**
`claude --plugin-dir ~/src/claude-code-mods/<mod>`.

**Where they run.** Built and used only in the terminal CLI on Fedora (Linux, systemd, cgroup v2).
The engine also loads user-scope mods in the local session the desktop app starts for its Code tab,
and draws them there (`desktop` surface); untested here. See [Setting up](#setting-up-on-another-machine-for-ai-agents)
for what each mod needs.

**This repo is the skills folder itself**, so `.gitignore` ignores everything and re-includes each
mod: a new mod needs a `!/<name>/` line or git won't see it. `.claude-plugin/types/` is generated
by the engine and stays untracked.

## Updates

Each mod has its own version (`plugin.json`) and a `CHANGELOG.md` in its folder; each release is a
git tag `<mod>--v<version>`.

- **Get them:** with auto-update on, Claude Code updates the mods after a session's first message
  and says `Plugin updated: <mod> · Run /reload-plugins to apply`. Without it nothing tells you;
  check by hand:
  ```sh
  claude plugin marketplace update schreibse-mods
  claude plugin update quiet-bash@schreibse-mods   # per mod; "already at the latest version" if none
  ```
- **What changed:** the mod's `CHANGELOG.md`. Read every version you skipped: a major version
  means you have to act (a new hook in `settings.json`, a new dependency, a removed command).
- **Notified outside Claude Code:** on GitHub, Watch → Custom → Releases. Each release carries the
  mod's changelog entry.
- **From a clone:** `git -C ~/.claude/skills pull --ff-only`, then read the changelogs of the mods
  whose version moved (`git -C ~/.claude/skills diff ORIG_HEAD -- '*/.claude-plugin/plugin.json'`).

## redact: secrets as tokens

betterleaks scans every prompt and tool result before it reaches the model. Each value it flags
becomes `‹secret:xxxxxxxx›` and stays hidden wherever it appears later, even where the scanner
would not recognise it again.

| The model's call | What happens |
|---|---|
| Write, Edit, NotebookEdit with a token | the real value is written to the file |
| Write that would drop a secret the file holds | refused: use Edit |
| Agent, SendMessage, TodoWrite with a token | passed on as the token |
| Any other tool with a token (Bash, WebFetch, MCP …) | refused, so the value never leaves |
| A token the mod no longer knows (after a restart) | refused, never restored wrongly |

**Cut-short output.** Before Bash or any tool with a `file_path`/`path` (Read, Grep, Edit …) runs, every file the call names (Bash: the first 10
words that could be paths, files up to 1 MB) is scanned whole, so `cut -c1-60 .env`,
`cut -d= -f2` or a Read of a few lines from a PEM key still come back as tokens. Multi-line
secrets are hidden line by line.
Bash words resolve against the directory each segment runs in (`cd sub && cut -c1-40 .env`),
and `~/`, `$HOME/` and `${HOME}/` expand to the home directory.

**Rules.** betterleaks' defaults plus `redact/betterleaks.toml`: Sentry DSN keys, and client
secrets too short for the generic rules. A client secret containing `dev`, `local`, `test`,
`example`, `changeme` or `placeholder` stays visible, so local dev clients keep working in commands.

**Not covered:**

- images; output with no file behind it, cut short (`git show HEAD:.env | cut …`,
  `printenv | cut …`); the transcript file's structured tool records, which keep real values
  (the model does not read them).
- the cut-short pre-scan misses globs (`cut -c1-40 *.env`), quoted paths with spaces and a `cd`
  inside a subshell (`(cd sub && cut -c1-40 .env)`).
- betterleaks' `client-secret` rule needs some entropy (≥ 3.0), so short, repetitive client
  secrets stay visible.
- values shorter than 8 characters are never hidden.
- a value restored into a file by Write/Edit can be read back transformed (`base64`, `rev`,
  `xxd`) or sent (`curl -T file`). redact keeps secrets out of the model's context by accident;
  it is not a sandbox against a model trying to get them.
- a subagent's report that quotes a `‹secret:…›` token is refused like any other tool call
  carrying one.

The vault lives in session memory: `/exit` forgets it.

The status line shows `redacted N` once a value is hidden: N counts vault entries, so a PEM key
counts once per line. A toast per call names the rules that hid new values. Without betterleaks the status line says
`off (no betterleaks)` and nothing is hidden. A betterleaks run that fails leaves that call
unredacted (values already in the vault stay hidden): one toast per failure streak, the status
says `off (betterleaks)`, and the next call scans again.


## mem-guard: memory rules for Bash

Every Bash command that names a Node tool (`node`, `npx`, `pnpm`, `npm`, `npm exec`, `yarn`, `nx`, `jest`,
`vitest`, `playwright`, `tsc`, `ngc`) runs as
`systemd-run --user --scope --slice=claude-cmd.slice -p MemoryMax=30% -p MemorySwapMax=4% -- bash -c '…'`,
so an overrun dies with exit 137 instead of taking the desktop down. Leading `cd … &&` stay
outside the wrapper, so the shell's directory still moves. A command that Claude Code's sandbox
(`sandbox.enabled`) runs is not wrapped: `systemd-run` inside it cannot reach the user bus. It runs
in the session's own scope, under `claude.slice`'s limits but without the 30 % cap. Two cases run
outside the sandbox and are still not wrapped: a command in `sandbox.excludedCommands`, and every
command while the sandbox is enabled but cannot start. Both also count once per session, not per
command, in the limits below.

The rules read what each part of a command runs (after `&&`, `|`, `;`, `&`, `$( )`, inside
`bash -c '…'`, following `cd`), never words it only mentions, so a commit message saying
`pkill -f` passes. Not looked into: `xargs`, `make`, `eval`, scripts.

**At once,** counted per scope or service anywhere in `claude.slice`, and per sandboxed command inside a session's scope, from one `ps` scan (skipped when `ps` fails):

- at most 2 heavy commands (jest, vitest, Playwright, a `node` script that imports Playwright, `tsc`, `ngc`, an nx task), a running dev server
  included; the nx daemon doesn't count;
- at most 2 dev servers (`nx serve`, `nx run x:serve`, a `serve*` script): the API and one app.

A command counts as heavy for these checks when it runs one of those tools, `docker compose up`, or a
`test`, `build`, `lint`, `typecheck`, `e2e` or `serve*` script.

**check-runner subagents** (an agent type of the owner's) only run checks: git commands that change
the tree or history, `sed -i`, `--write`/`--fix`, starting or stopping servers or processes, and
writes outside `/tmp` are refused with "Report the failure instead of fixing it".

**Assumes** this setup; the messages name it:

- a `claude-cmd.slice` user unit. Without it systemd makes the slice with no limit of its own:
  each command is still capped at 30 % of RAM, but the headroom check has nothing to measure and stays off:
  ```ini
  # ~/.config/systemd/user/claude-cmd.slice
  [Slice]
  MemoryMax=30%
  MemorySwapMax=4%
  ```
  A full slice can livelock without ever reaching the OOM killer, so let systemd-oomd kill a
  scope in it under sustained pressure:
  `systemctl --user set-property claude-cmd.slice ManagedOOMMemoryPressure=kill ManagedOOMMemoryPressureLimit=50%`.
  systemd turns a percentage into bytes of the machine's RAM (on 27 GiB: 8.2G and 1.1G), so the
  same unit fits any machine. Check what a machine gets:
  `systemd-run --user --scope -q -p MemoryMax=30% -- sh -c 'cat /sys/fs/cgroup$(cut -d: -f3 /proc/self/cgroup)/memory.max'`
- a dev API served on port 4700: the refusal messages say `fuser -k 4700/tcp`.
- repos whose heavy scripts have a `:lite` twin (`lint:affected:lite`, `typecheck:lite`,
  `test:affected:lite`) and a slow `ci:local` script.

## usage-percent: not covered

- On GitHub only the newest workflow run of the branch is shown.
- A remote using an SSH host alias (`git@work:org/repo`) reads as `ci no login (work)` though
  you are logged in.
- A server counts as the session's when it runs inside the session's root, or in a container whose
  compose project lives there. Two sessions on one checkout both see its servers.

## herdr: images and links

Under herdr (here inside Ghostty), quiet-bash's thumbnails draw only their
alt text, and links in mr-banner, coderabbit-band and Claude's own output aren't clickable.

**Cause:** Claude Code turns on kitty graphics only for terminals whose `XTVERSION` answer is
`kitty` (≥ 0.28) or starts with `ghostty`, and hyperlinks only for terminals it recognises. herdr
forwards both, but answers with its own name, so Claude Code turns both off.

**Fix:** force both on, inside herdr only, before Claude Code starts (it reads them at startup):

```sh
# ~/.bashrc.d/herdr-terminal.sh
if [ -n "$HERDR_ENV" ]; then
    export CLAUDE_CODE_FORCE_TERMINAL_IMAGES=1
    export FORCE_HYPERLINK=1
fi
```

The `herdr` client forks its server into the client's own cgroup, so a server started inside a
Ghostty window dies with that window and takes every pane with it. A wrapper in `~/.bashrc.d`
starts the first server in its own scope under `app.slice` instead; every other call, `herdr plugin
…` included, goes straight through:

```sh
# ~/.bashrc.d/herdr-scope.sh
herdr() {
    if [ $# -eq 0 ] && [ -z "$HERDR_ENV" ] && ! command herdr status server 2>/dev/null | grep -q '^status: running'; then
        systemd-run --user --scope -q --slice=app.slice --unit="herdr-$(date +%s)" "$HOME/.local/bin/herdr"
    else
        command herdr "$@"
    fi
}
```

Also turn on herdr's kitty graphics passthrough (off by default) in `~/.config/herdr/config.toml`:

```toml
[experimental]
kitty_graphics = true
```

Then `herdr server reload-config`, open a **new** herdr pane (old panes keep the old environment)
and start Claude Code there. Check it: `/thumb /path/to/some.png` should draw the picture.

### herdr-link-toast (a herdr plugin, not a Claude Code mod)

herdr opens a ctrl+clicked link in the background with no feedback, and ignores `file://` links
altogether. [herdr-link-toast](herdr-link-toast/) opens `http(s)` links with `xdg-open` and shows a
toast. It also opens the path in quiet-bash's thumbnail captions, which link to
`http://localhost/open-file/<path>` because `file://` isn't clickable in herdr. Such a link opens
only when the path ends in `.png`; any other gets a "Could not open link" toast. Needs `python3` ≥ 3.9.
Install:

```sh
herdr plugin link ~/.claude/skills/herdr-link-toast
```

### needs-you in the herdr sidebar

needs-you reports two tokens on its own pane (`herdr pane report-metadata`): `$ask` (`⏸`) while a
`⏸ Needs you` line is open, `$pick` (`?`) while an AskUserQuestion picker is open. herdr draws
them only where the agent row names them, in `~/.config/herdr/config.toml`:

```toml
[ui.sidebar.agents]
rows = [["state_icon", { token = "$ask", fg = "#f5a623", bold = true }, { token = "$pick", fg = "#f5a623", bold = true }, "machine", "workspace", "tab"], ["agent"]]
```

`fg` takes hex only. The row layout is the client's: after editing, choose **reload config** in
herdr's menu (`herdr server reload-config` does not reload it).

### herdr-tamagoxtix (a herdr plugin, not a Claude Code mod)

The herdr half of tamagoxtix, unchanged from upstream: the monster's face in the sidebar, a
usage popup (`herdr plugin action invoke tamagoxtix.stats`) and, on request, a status area right of
the tabs and herdr colors from the palette (`tamagoxtix.theme-install`; `theme-uninstall` restores
herdr's own look). It edits `~/.config/herdr/config.toml` only for those actions. Needs herdr
0.9.0+ and Node.js 18+. Install:

```sh
herdr plugin link ~/.claude/skills/herdr-tamagoxtix
```

Without herdr, in plain kitty or Ghostty, none of this is needed. Terminals without the kitty
graphics protocol show the thumbnail's alt text (its path).

## Links in other terminals

Claude Code draws a link as a clickable span only in terminals it recognises. In any other one it
prints the link's text and then its URL, in every mod that draws links. Kwi (KDE's libghostty
terminal, `TERM_PROGRAM=kwi`) is one: it renders OSC 8 links, but Claude Code does not know it.

**Fix:** force hyperlinks on, in that terminal only, before Claude Code starts:

```sh
# ~/.bashrc
if [ "$TERM_PROGRAM" = kwi ]; then export FORCE_HYPERLINK=1; fi
```

Under herdr, see [herdr: images and links](#herdr-images-and-links).

## Setting up on another machine (for AI agents)

Read before installing for someone. The mods were written for one machine; several carry its names
and need Linux.

**1. Check the host.** Mods need Claude Code 2.1.287+. They load in the terminal CLI and, from
`~/.claude/skills`, in a desktop app's local Code-tab session. A desktop-app session can also be
given a folder through `CLAUDE_CODE_PLUGIN_DIRS` in the `env` block of `~/.claude/settings.json`.
Nothing here has been tried in the desktop app, VS Code, JetBrains, macOS, WSL or native Windows:
say so to the person instead of promising it works.

**2. Pick mods by platform.**

| Works anywhere | Needs Linux | Never on macOS or Windows |
|---|---|---|
| quiet-spinner, reminder-log, mr-banner, coderabbit-band, redact (with `betterleaks`), handover, review-walk, tamagoxtix (Node.js 18+, a Nerd Font); usage-percent's `ctx/5h/wk` and pipeline parts | usage-percent's memory and dev-server parts (cgroup v2, `/proc`, `pwdx`; they stay empty elsewhere); **stack-down** (`ps`, `/proc/<pid>/cwd`, `setsid`); **task-meter** (`ps`, `/proc/<pid>/fd`) | **mem-guard**: it wraps every Node command in `systemd-run`, so without systemd every `node`/`pnpm`/`nx` call fails. Leave it out. herdr-link-toast: Linux, herdr, GNOME |

- **Windows:** quiet-bash, redact and handover read POSIX paths (`/`, `~`). There, quiet-bash
  thumbnails and redact's Bash pre-scan find nothing, and handover leaves spent files behind.
- **Surfaces:** quiet-bash thumbnails draw only in a terminal with kitty graphics (kitty, Ghostty).
  Bands and the usage row show in the terminal and the desktop app, not in VS Code or on mobile.
  `/handover-copy` can't copy from the desktop app.

**3. Adapt to the OS you are on.** The mods do not detect the OS; you are running on it, so adapt
the person's copy and test it there. The plugin API has no OS call: on Windows `$.env.get('OS')` is
`Windows_NT`, elsewhere `uname -s` says `Darwin` or `Linux`. Known gaps:

- **mem-guard** off Linux: leave it out. To keep its command-only rules (jest worker cap, `:lite`,
  `pkill -f`, `ci:local`), skip `scoped()` and the `ps`/cgroup checks when `systemd-run` is missing.
- **handover** on Windows: `HOME` may be unset (`USERPROFILE`), and spent sentences are removed
  with `rm`.
- **quiet-bash, redact** on Windows: path parsing knows `/` and `~` only, not `C:\…`.
- **usage-percent** on macOS: no `pwdx` (`lsof -a -d cwd -p <pid>` instead); the memory zone needs
  cgroup v2 and stays empty.
- **herdr-link-toast**: Linux, herdr and GNOME only; another OS needs its own
  notifier, not a port.

Write each OS change as its own commit with a test, so it can come back upstream.

**4. Replace the owner's names.** Names in this README and in the messages are examples from the
owner's repos; use the person's own. The dev-server rules only work with the real project
names: read them from the repo (`npx nx show projects`).

| Mod | Owner-specific | Where |
|---|---|---|
| mem-guard | `claude-cmd.slice` and its 30 % / 4 % limits; port 4700; `:lite` scripts; `ci:local` "~45 min"; the `check-runner` agent type; 2 heavy commands, 2 dev servers | `hooks/rules.ts`, `hooks/register.ts` |
| usage-percent | `claude.slice` (usage) and `app.slice` (pressure) under the user manager; Nx repos only (`nx.json`) | `hooks/register.tsx` |
| stack-down | another session is a process whose command is `claude` (native install); an npm install runs as `node …/cli.js`, goes unseen, and its repo's Compose stacks go down anyway | `hooks/targets.ts` |
| mr-banner, coderabbit-band, quiet-bash, issue-line | the GitLab MCP server named `gitlab` (`mcp__gitlab__…`) | `hooks/*.ts(x)` |
| coderabbit-band, usage-percent, issue-line | any remote that isn't GitHub (or Azure) is taken for GitLab | `hooks/register.tsx` |
| tamagoxtix | none: upstream's code, plus the band chaining | – |

**5. Install and check.** Install as above (from a clone when you adapted a mod: an update replaces a marketplace copy), then run `claude plugin validate <mod>` and
`claude plugin test <mod>` for each mod you install. Start a new session and check what the person
should now see: the usage row, a tool row with `✓`, and for redact, nothing until it hides a value, then `redacted N` in the status line.

## Developing

Each mod is `.claude-plugin/plugin.json`, `hooks/hooks.json` and `hooks/register.ts(x)`, plus
`types/index.d.ts` when it keeps session state. Per mod:

```sh
claude plugin validate <mod>   # what it hooks and calls, and what the engine would refuse
claude plugin test <mod>       # its *.test.ts(x)
tsc -p <mod>                   # once the engine has laid .claude-plugin/types/
```

Edits in `~/.claude/skills` hot-reload into running sessions that loaded the mod.

**tamagoxtix follows upstream by patch.** `tamagoxtix/` is upstream's `claude/` and
`herdr-tamagoxtix/` its `herdr/`, forked at the commit the mod's CHANGELOG names. To take a newer
upstream, apply its diff over the fork and resolve what the fork changed (the band hook in
`register.tsx`), then bump the version past upstream's:

```sh
git -C /path/to/upstream diff <forked-at>..<new> -- claude | git -C ~/.claude/skills apply -p2 --directory=tamagoxtix --3way
git -C /path/to/upstream diff <forked-at>..<new> -- herdr  | git -C ~/.claude/skills apply -p2 --directory=herdr-tamagoxtix --3way
```

### Band order

The engine loads the user-tier hooks modules in the skills directory's on-disk order, and the first
loaded is the outermost: its `ui.render` hook wraps the others' output. For the bands above the prompt
that decides who stacks under whom: tamagoxtix indents the bands beneath it under its caption column, so
task-meter must come after it and repo-line (full width, at the very bottom) before it. A clone creates
the directories alphabetically, which gives `repo-line < tamagoxtix < task-meter`. On a filesystem that
lists directories in creation order (btrfs), re-create an entry to move it after the others:
`mv tamagoxtix x && mv x tamagoxtix`. `claude -p ok --debug` writes the order to `~/.claude/debug/`.

Mods installed from the marketplace load in install order instead (the order of
`~/.claude/plugins/installed_plugins.json`), and a newly installed mod loads last. Install repo-line
before tamagoxtix and task-meter after it, and home-watch after every other mod; to move a mod,
uninstall and reinstall the ones that must follow it. issue-line and usage-percent both wrap `PromptHint`: install usage-percent first, so issue-line, loaded later and inside it, sits on the hint row and usage-percent's row stays under it at full width. A skills-dir clone lists issue-line before usage-percent, which makes issue-line the outer one; re-create it to move it after: `mv issue-line x && mv x issue-line`. A mod's `$.store` is keyed by plugin id, so switching a mod from a skills-dir copy to an
installed one starts it with an empty store.

### Releasing a mod

Marketplace users only get a change once the mod's `version` moves, so a change meant for them
bumps it in the same commit:

1. Bump `version` in `<mod>/.claude-plugin/plugin.json`: major when users must act, minor for a
   feature, patch for a fix.
2. Add `## <version> — <date>` to `<mod>/CHANGELOG.md`, with an **Action needed** line on a major.
3. `claude plugin validate --strict .` (the marketplace) and `claude plugin validate --strict <mod>`.
4. Commit and push, then `claude plugin tag --push <mod>`.
5. `gh release create <mod>--v<version> --verify-tag --title "<mod> <version>" --notes-file <entry>`,
   with the new changelog entry as the notes; links in it must be absolute.

## License

[MIT](LICENSE). tamagoxtix keeps its upstream author's MIT licence in its own `LICENSE`.
