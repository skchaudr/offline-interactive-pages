# Headless AI triggers (`ai-agents.yml`)

One-shot questions run through shell wrappers in `~/.dotfiles/zsh/modules/31-agent-capture.zsh`.

- Short trigger: dispatch in the background, then read with `agent-runs` / `;fzb`.
- Add `f`: run in the foreground and show only the clean answer.
- Add `p`: pipe the preceding command into the prompt.
- Add `c`: use the clipboard as input.
- Interactive work still uses the original `grok`, `pi`, `codex`, `claude`, `agy`, and `hermes` binaries.

## Main grid

| Agent | Background | Foreground | Pipe | Clipboard |
|---|---|---|---|---|
| Grok | `;grk` | `;grkf` | `;grkp` / `;grkfp` | `;grkc` / `;grkfc` |
| Pi | `;pi` | `;pif` | `;pip` / `;pifp` | `;pic` / `;pifc` |
| Codex Terra | `;cdx` or `;cdxt` | `;cdxf` or `;cdxft` | `;cdxp` / `;cdxfp` | `;cdxc` / `;cdxfc` |
| Claude | `;cla` | `;claf` | `;clap` / `;clafp` | `;clac` / `;clafc` |
| Antigravity | `;agy` | `;agyf` | `;agyp` / `;agyfp` | `;agyc` / `;agyfc` |
| Hermes | `;hrm` | `;hrmf` | `;hrmp` / `;hrmfp` | `;hrmc` / `;hrmfc` |

The bare prompt triggers include a trailing space to avoid prefix collisions. Type the trigger and space; Espanso inserts the wrapper with the cursor inside its quoted prompt.

## Codex 5.6 routes

| Trigger | Wrapper | Route |
|---|---|---|
| `;cdxs` | `cdxsbg` | `gpt-5.6-sol` — heavy |
| `;cdxt` | `cdxtbg` | `gpt-5.6-terra` — medium |
| `;cdxl` | `cdxlbg` | `gpt-5.6-luna` — light |
| `;cdx` | `cdxbg` | balanced default → Terra |

For Sol/Terra/Luna pipe or clipboard input, append `p` or `c`: `;cdxsp`, `;cdxtc`, `;cdxlp`. Foreground prompt forms are `;cdxfs`, `;cdxft`, and `;cdxfl`.

All three slugs were verified against Codex CLI `0.144.3`. Codex uses `--skip-git-repo-check`, `--ephemeral`, and `--output-last-message`; only the final model answer enters `latest.txt`.

## Shell wrappers

| Foreground | Background | Backend |
|---|---|---|
| `grk` | `grkbg` | `grok -p` |
| `pir` | `pibg` | `pi -ne --no-session -p`, DeepSeek V4 Pro/high |
| `cdx` / `cdxs` / `cdxt` / `cdxl` | `cdxbg` / model-specific `*bg` | Codex exec, Terra default |
| `cld` | `cldbg` | `claude -p --output-format text --no-session-persistence` |
| `agyr` | `agybg` | `agy -p` |
| `hrm` | `hrmbg` | `hermes -z --accept-hooks` (oneshot final text only) |

## Output contract

Answer bodies only:

```text
~/.cache/ai-agents/{grok,pi,codex,claude,agy,hermes}/latest.txt
```

Warnings, startup banners, and Codex's normal exec transcript:

```text
~/.cache/ai-agents/.diagnostics/<agent>.log
```

`agent-runs` indexes the answer logs and ignores the hidden diagnostics directory. A failed background run adds one concise failure line to its answer section with the diagnostics path.

## `agent-call` model picker

`agent-call` is the fzf dispatcher for clean background one-shots. The route list and model preview each receive 50% of the picker width.

| Control | Action |
|---|---|
| `Enter` | Select the route, then type a question in the second fzf prompt |
| `Ctrl-V` | Dispatch the current macOS clipboard to the selected route immediately |
| `Esc` / `Ctrl-C` / `Ctrl-G` | Cancel |

### Complete route matrix

| Route | Picker label | Background wrapper | Model / effort |
|---|---|---|---|
| `grok` | Grok Composer 2.5 | `grkbg` | `grok-composer-2.5-fast` — fast + strong |
| `grok45` | Grok 4.5 | `grk45bg` | `grok-4.5` — frontier + vision |
| `luna` | Codex Luna | `cdxlbg` | `gpt-5.6-luna` — light |
| `terra` | Codex Terra | `cdxtbg` | `gpt-5.6-terra` — medium |
| `sol` | Codex Sol | `cdxsbg` | `gpt-5.6-sol` — heavy |
| `pi-spark` | Pi Codex Spark | `pisparkbg` | `openai-codex/gpt-5.3-codex-spark` — high thinking |
| `pi-flash` | Pi DeepSeek V4 Flash | `piflashbg` | `deepseek/deepseek-v4-flash` — max thinking |
| `pi-sol` | Pi Codex Sol | `pisolbg` | `openai-codex/gpt-5.6-sol` — high thinking |
| `claude-haiku` | Claude Haiku | `cldhaikubg` | current `haiku` subscription alias |
| `claude-sonnet` | Claude Sonnet 5 | `cldsonnetbg` | current `sonnet` subscription alias |
| `claude-opus` | Claude Opus 4.8 | `cldopusbg` | current `opus` subscription alias |
| `claude-fable` | Claude Fable | `cldfablebg` | current `fable` subscription alias while available |
| `agy-flash` | Agy Gemini 3.5 Flash | `agyflashbg` | `Gemini 3.5 Flash (High)` |
| `agy-pro` | Agy Gemini 3.1 Pro | `agyprobg` | `Gemini 3.1 Pro (High)` |
| `agy-sonnet` | Agy Claude Sonnet 4.6 | `agysonnetbg` | `Claude Sonnet 4.6 (Thinking)` |
| `agy-opus` | Agy Claude Opus 4.6 | `agyopusbg` | `Claude Opus 4.6 (Thinking)` |
| `hermes` | Hermes | `hrmbg` | configured Hermes model/provider via `hermes -z` |

Compatibility route aliases:

- `agent-call --route pi` → `pi-flash`
- `agent-call --route claude` → `claude-sonnet`
- `agent-call --route agy` → `agy-flash`

The original Espanso defaults remain stable and are separate from those picker aliases:

| Trigger | Existing default wrapper |
|---|---|
| `;grk ` | `grkbg` — Grok Composer 2.5 |
| `;pi ` | `pibg` — DeepSeek V4 Pro/high |
| `;cla ` | `cldbg` — configured Claude default |
| `;agy ` | `agybg` — configured Antigravity default |
| `;hrm ` | `hrmbg` — Hermes oneshot (`hermes -z`) |

Direct usage:

```bash
agent-call
agent-call --list
agent-call --route grok45 "compare these approaches"
agent-call --route claude-fable --clipboard
agent-call --route agy-opus "find the deepest architectural risk"
agent-call --route hermes "summarize this plan"
agent-call --route hermes --fg "one-shot in the TTY"
```

Ghostty pairs the lifecycle:

| Key | Tool | Role |
|---|---|---|
| `Cmd+Shift+[` | `agent-runs` | Browse previous clean answers |
| `Cmd+Shift+]` | `agent-call` | Dispatch a new one-shot question |

The live implementation is `~/bin/agent-call`; its split is set by `--preview-window 'right:50%:wrap'`. Model execution remains authoritative in `~/.dotfiles/zsh/modules/31-agent-capture.zsh`.

### Verification record

Verified on 2026-07-14:

- All 16 picker routes resolve to their intended background wrappers.
- Both Grok models and all three alternate Pi routes returned exact clean smoke-test answers.
- Claude Haiku, Sonnet, Opus, and Fable each returned exact clean smoke-test answers.
- All four Antigravity routes returned exact clean smoke-test answers; Antigravity logs confirmed each requested model label.
- Antigravity requires model selection before its prompt flag: `agy --model "$model" -p "$prompt"`.
- `zsh -n`, route dry-runs, the live fzf launch, and documentation diff checks passed.

DeepSeek V4 Flash uses Pi's `max` thinking level and is intentionally the slow route. Claude aliases follow Anthropic's current subscription mappings; Fable remains available only while the subscription exposes that alias.

Pi's headless wrapper unsets inherited `FORCE_COLOR` because Pi print mode sets `NO_COLOR`; that removes Node's color-variable warning. Stale unavailable model IDs were also removed from Pi's `enabledModels` list.

## Examples

```bash
;cdxl explain this error in three bullets
;cdxs audit the architecture and identify the deepest risk
git diff | ;cdxtp summarize the behavior change
;cla compare these two approaches
;agy answer this using the current workspace

agent-runs
agent-call
```

`;;ai` opens the Espanso choice palette. Raw Grok two-turn triggers remain under `;grkr*` and `;grkra*`.

After edits, reload the shell module and restart Espanso:

```bash
source ~/.dotfiles/zsh/loader.zsh
espanso restart
```
