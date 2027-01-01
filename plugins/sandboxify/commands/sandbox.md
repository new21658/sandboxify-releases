---
description: Show or change how sandboxify runs this project (status, mode, on, off, allow-host, use-local, idle-timeout, fallback, prepared, diff, apply)
argument-hint: "[status | mode [hybrid|full] | on | off | allow-host <command> | deny-host <command> | use-local <ports> | no-local <ports> | local-auto on|off | auto-setup on|off | idle-timeout <minutes> | fallback [on|off] | prepared [on|off|clear] | diff | apply]"
allowed-tools: Bash(sandboxify status:*), Bash(sandboxify mode:*), Bash(sandboxify fallback:*), Bash(sandboxify prepared:*), Bash(sandboxify diff:*), Bash(sandboxify apply:*)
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
| `use-local <ports>`       | `sandboxify mode use-local <ports>`             |
| `no-local <ports>`        | `sandboxify mode no-local <ports>`              |
| `local-auto on`           | `sandboxify mode local-auto on`                 |
| `local-auto off`          | `sandboxify mode local-auto off`                |
| `auto-setup on`           | `sandboxify mode auto-setup on`                 |
| `auto-setup off`          | `sandboxify mode auto-setup off`                |
| `idle-timeout <minutes>`  | `sandboxify mode idle-timeout <minutes>`        |
| `fallback`                | `sandboxify fallback`                           |
| `fallback on`             | `sandboxify fallback on`                        |
| `fallback off`            | `sandboxify fallback off`                       |
| `prepared`                | `sandboxify prepared`                           |
| `prepared on`             | `sandboxify prepared on`                        |
| `prepared off`            | `sandboxify prepared off`                       |
| `prepared clear`          | `sandboxify prepared clear`                     |
| `diff [args]`             | `sandboxify diff [args]`                        |
| `apply [args]`            | `sandboxify apply [args]`                       |

Rules:

- Run only the one command from the table, as a single plain command: no `&&`, `;`,
  pipes, redirections, `cd`, environment variables or the `SANDBOXIFY_HOST=1` prefix.
  `<command>` must be one bare command name (letters, digits, `.`, `_`, `+`, `-`);
  `<ports>` must be port numbers joined by commas with no spaces (`5432,6379`);
  `<minutes>` must be digits only. If an argument is not, or the arguments match no
  row, show the table above and run nothing.
- The commands that change the integration (`mode …` with an action, `on`, `off`,
  `allow-host`, `deny-host`, `use-local`, `no-local`, `local-auto`, `auto-setup`,
  `idle-timeout`, `fallback on|off`, `prepared on|off|clear`, `apply`) ask the user for approval before they run. That
  is intended: the user typed `/sandbox`, so they approve it themselves.
- `sandboxify apply` without `--yes` only lists the changes (it cannot ask for
  confirmation here); the user applies them with `/sandbox apply --yes`. Never add
  `--yes` or `--include-guarded` yourself.
- Show the command's output to the user as it is, briefly, and stop. Do not retry a
  command the user declined, and do not run anything else.
