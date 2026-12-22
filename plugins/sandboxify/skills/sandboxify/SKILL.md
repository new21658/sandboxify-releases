---
name: sandboxify
description: How shell commands run in this project when the sandboxify plugin is on - auto-routing to the Project sandbox (Hybrid mode), running dev servers, workers, databases and tests in it (Port forwards, Local services, worktrees), Full mode with the sandboxify MCP tools, SANDBOXIFY_HOST=1, exit code 125 (fail closed) and /sandbox. Read it before starting a dev server or a test stack, and when a command was rewritten to `sandboxify run`, failed with exit 125, or was denied by sandboxify.
user-invocable: false
---

# Working with sandboxify

This project uses sandboxify. Your commands do not run on the user's machine (the
**Workstation**): they run in the **Project sandbox**, a microVM on one of the team's
**Nodes**. Every session in this project folder shares the same Project sandbox; if it
ends, the next command gets a new one. The session-start line tells you the current mode.

## Hybrid mode (the default)

- Project files stay on the Workstation. Read, Edit, Write, Glob and Grep work on them
  as usual.
- Shell commands are routed automatically. Run them the normal way with the Bash tool;
  a PreToolUse hook rewrites `bun test` into `sandboxify run -- bun test`. That copies
  the project's changed files into the Sandbox, runs the command there, and copies the
  file changes back to the Workstation afterwards (**Pull-back**). Do not type
  `sandboxify run` yourself.
- A few read-only commands stay on the Workstation: the **Host list** (`git`, `gh`,
  `ls`, `cat`, `grep`, `rg`, `head`, `tail`, `wc`, `pwd`, `which`, `echo`, `cd`, plus
  anything the user added). A plain command stays there, and so does a list of them
  joined by `&&`, `||`, `;` or `|` (`cd crates && git diff | head`) when every part is
  on the Host list. Anything with redirections, `$(…)`, `$VAR`, a non-Host-list part,
  or a `cd` out of the working folder followed by `git`/`gh` goes to the Sandbox, and
  so do git commands
  that can run other programs or reach another repository (`git -C`, `git -c`, `clone`,
  `init`, `submodule`, `grep -O`, `--ext-diff`, …).
- Pull-back never writes paths that can run code on the Workstation (`.git/`, `.envrc`,
  editor and agent settings, …). To change those, edit them with Edit/Write.
- If something really must run on the Workstation (for example it needs the user's
  local tools or devices), prefix it with `SANDBOXIFY_HOST=1 `, e.g.
  `SANDBOXIFY_HOST=1 make deploy`. Claude Code's normal permission rules then apply to
  it, as to any Workstation command. Use this sparingly and say why.

## Running a dev stack (Hybrid mode)

Run tests, dev servers, workers and headless browsers **in the Project sandbox first**.
Do not move a stack to the Workstation because it has servers, needs a database, or
lives in a worktree: each of those works in the Sandbox.

- **Worktrees.** A git worktree (for example under a gitignored `worktrees/` folder) is
  a project of its own with its own Project sandbox. `cd worktrees/x && bun test` runs
  in that worktree's Sandbox automatically, and so does every command once the Bash
  cwd is inside it (`cd worktrees/x` alone stays on the Workstation and moves the cwd).
- **Servers and workers.** Start each one with the Bash tool's `run_in_background`, not
  with `&` or `nohup`. While it runs, the Sandbox stays up (no Idle timeout) and every
  port it listens on is forwarded to the Workstation's `localhost` (a line such as
  `→ localhost:3023 forwards port 3023 in the Sandbox` says which port; it may be the
  next free one). A browser or Playwright on the Workstation can open that URL. A
  server started with `&` keeps running, but gets no forward and dies when the Sandbox
  goes idle.
- **Databases and APIs on the Workstation** (Docker Postgres, MySQL, Redis, another
  project's API): the ones the project's `.env*` or compose file names, or that sit on
  a well-known database port, are reachable in the Sandbox at `127.0.0.1:<port>` while
  they listen on the Workstation (**Local services**, detected on every command; the
  session-start line lists them). Keep `localhost` URLs as they are. If one the stack
  needs is missing, ask the user to type `/sandbox use-local <port>`; do not switch the
  stack to the Workstation.
- **Services inside the Sandbox** instead: the repository's `.sandboxify.toml` `setup`
  installs them once per Project sandbox (`apt-get install -y postgresql redis-server`);
  there is no Docker in the Sandbox.
- The Sandbox has no `.git`: run git commands as they are (they stay on the
  Workstation, on the Host list), not inside a `sandboxify run` line.
- **What cannot run in the Sandbox:** UDP other than DNS is not carried, so WebRTC media
  (LiveKit rooms, calls) does not work there; nor do local devices or GUI apps. Only
  those parts go to the Workstation with `SANDBOXIFY_HOST=1`; say which limit applies.
- If the Sandbox ended between commands (a line says it was replaced, e.g.
  `idle_timeout`), the next command gets a new one and the tree is pushed again;
  restart the background servers. The user can lengthen it with
  `/sandbox idle-timeout <minutes>`.

## Full mode

- The agent works only in the Project sandbox; the Workstation is not changed until the
  user applies the result (`/sandbox diff`, `/sandbox apply`).
- The Project sandbox is seeded with a copy of the project when the session starts (the
  session-start line says so). The project is at `/workspace` in the Sandbox.
- Workstation Read, Edit, Write, Glob, Grep and Bash are denied. Use the sandboxify MCP
  tools instead: `exec`, `read_file`, `write_file`, `list_dir` (they act on the Project
  sandbox when you give no `sandbox_id`). Run tests and other commands with `exec`, e.g.
  `{"cmd": ["sh", "-c", "bun test"], "cwd": "/workspace"}`.
- Do not copy files to or from the Workstation with `upload`, `upload_dir` or `download`
  for this project: the user reviews and applies your changes with `/sandbox diff` and
  `/sandbox apply`. Do not edit `/var/tmp/sandboxify-seed` in the Sandbox (the seed's
  copy, used for the diff).
- `sandboxify status --project` and `sandboxify diff` still run through Bash.

## Outside a project

In `/`, the home folder or a temp folder there is no project and no Project sandbox:
nothing is rewritten, and any Bash command that is not on the Host list asks the user
first, because it would run on the Workstation. `cd` into the project instead.

## When it fails: exit code 125 means fail closed

`sandboxify run` exits with **125** when it could not run the command in the Sandbox
(the control plane is unreachable, no Node has room, the token is wrong, …). The
command did **not** run anywhere. This is deliberate: sandboxify never falls back to the
Workstation.

- Do not work around it: no `SANDBOXIFY_HOST=1`, no other shell, no copying the command
  into a script, no switching tools to get it to run on the Workstation.
- Tell the user the reason printed on stderr and stop that line of work until they fix
  it (`sandboxify status --project` shows the state).
- The same goes for a command or file tool that sandboxify denies because it cannot read
  its settings (`projects.toml`): tell the user the reason; do not work around it.

The same applies when the hook **denies** a tool call: report the reason to the user.

## Only the user turns it off

Never turn the integration off or loosen it yourself: do not run `sandboxify mode off`,
`mode hybrid`/`full`, `allow-host`, `deny-host`, `use-local`, `no-local`, `local-auto`,
`idle-timeout` or `apply`, and do not edit
sandboxify's config files under `~/.config/sandboxify/`. Those commands ask the user
anyway. If the integration is in your way, explain why and suggest the `/sandbox`
command the user can type. `sandboxify status --project` and `sandboxify diff` are
read-only and fine to run.

## The user's `/sandbox` command

- `/sandbox` or `/sandbox status`: mode, Project sandbox id and its Node
- `/sandbox mode [hybrid|full]`, `/sandbox on`, `/sandbox off`
- `/sandbox allow-host <command>` / `deny-host <command>`: change the Host list
- `/sandbox use-local <ports>` / `no-local <ports>` / `local-auto on|off`: Local services
- `/sandbox idle-timeout <minutes>`: the next Project sandbox's Idle timeout
- `/sandbox diff`, `/sandbox apply`: review and apply Full mode changes to the
  Workstation
