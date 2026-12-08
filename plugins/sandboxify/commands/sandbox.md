---
description: Show or change how sandboxify runs this project (status, mode, on, off, allow-host, diff, apply)
argument-hint: "[status | mode [hybrid|full] | on | off | allow-host <command> | deny-host <command> | diff | apply]"
allowed-tools: Bash(sandboxify status:*), Bash(sandboxify mode:*), Bash(sandboxify diff:*), Bash(sandboxify apply:*)
disable-model-invocation: true
---

The user typed `/sandbox $ARGUMENTS` to manage the sandboxify integration for this
project. Current state (from `sandboxify status --project`, run on the Workstation):

!`sandboxify status --project`

Do exactly one thing, according to the first word of the arguments (`$ARGUMENTS`):

| Arguments                 | Run with the Bash tool, exactly                 |
|---------------------------|-------------------------------------------------|
| *(none)* or `status`      | nothing more: show the state above              |
| `mode`                    | `sandboxify mode`                               |
| `mode hybrid`, `hybrid`   | `sandboxify mode hybrid`                        |
| `mode full`, `full`       | `sandboxify mode full`                          |
| `on`, `mode on`           | `sandboxify mode on`                            |
| `off`, `mode off`         | `sandboxify mode off`                           |
| `allow-host <command>`    | `sandboxify mode allow-host <command>`          |
| `deny-host <command>`     | `sandboxify mode deny-host <command>`           |
| `diff [args]`             | `sandboxify diff [args]`                        |
| `apply [args]`            | `sandboxify apply [args]`                       |

Rules:

- Run only the one command from the table, as a single plain command: no `&&`, `;`,
  pipes, redirections, `cd`, environment variables or the `SANDBOXIFY_HOST=1` prefix.
  `<command>` must be one bare command name (letters, digits, `.`, `_`, `+`, `-`); if it
  is not, or the arguments match no row, show the table above and run nothing.
- The commands that change the integration (`mode …` with an action, `on`, `off`,
  `allow-host`, `deny-host`, `apply`) ask the user for approval before they run. That
  is intended: the user typed `/sandbox`, so they approve it themselves.
- `sandboxify apply` without `--yes` only lists the changes (it cannot ask for
  confirmation here); the user applies them with `/sandbox apply --yes`. Never add
  `--yes` or `--include-guarded` yourself.
- Show the command's output to the user as it is, briefly, and stop. Do not retry a
  command the user declined, and do not run anything else.
