# Sibyl Espanso — `;sy ` prefix

Prefix is `;sy` plus a space. Type `;sy c` (space before `c`). Compact forms exist for the four hottest commands.

Picker: `;sycall` or `;;sy`. That opens `sibyl-call`, which draws the memory loop.

## Memory loop

```
CONTEXT → ACT → REMEMBER → REFLECT → (sharper next context)
```

| Trigger | Expands to |
|---|---|
| `;sy ` | `sibyl ` |
| `;sy c` / `;syc` | `sibyl context ""` |
| `;sy r` / `;syr` | `sibyl remember "" ""` |
| `;sy rr` | `sibyl remember "" "" --kind rule` |
| `;sy f` | `sibyl reflect "" --persist` |
| `;sy a` | `sibyl capture ""` |
| `;sy k` | `sibyl correct ` |

## Knowledge & graph

| Trigger | Expands to |
|---|---|
| `;sy e` / `;sye` | `sibyl explore related ` |
| `;sy s` / `;sysh` | `sibyl show ` |

## Task workflow

| Trigger | Expands to |
|---|---|
| `;sy t` | `sibyl task list --status todo,doing` |
| `;sy ts` | `sibyl task start ` |
| `;sy tc` | `sibyl task complete  --learnings ""` |

## Synthesis, sources, projects

| Trigger | Expands to |
|---|---|
| `;sy y` | `sibyl synthesis draft ""` |
| `;sy w` | `sibyl crawl add "" --name ""` |
| `;sy i` | `sibyl ingest claude-code ` |
| `;sy o` | `sibyl docs list` |
| `;sy p` | `sibyl project link ` |

## Picker

| Trigger | Expands to |
|---|---|
| `;sycall` | `sibyl-call` |
| `;;sy` | choice palette of the same commands |

`sibyl-call` lives in `~/.dotfiles/zsh/bin/sibyl-call` (`~/bin/sibyl-call`). Digit-jump 0–9 through the loop and tasks. Preview names the step, the exact command, an example, and the next step.

Reload matches: `espanso restart`
