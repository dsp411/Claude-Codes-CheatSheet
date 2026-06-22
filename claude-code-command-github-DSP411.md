# Claude Code: Complete Command Reference

Sourced from Anthropic's official docs (docs.claude.com / code.claude.com), current as of June 2026. A lot of "secret commands" lists circulating online are blog speculation — this sticks to what's actually documented. Availability of any given item depends on your platform, plan, and Claude Code version.

---

## 1. Install & launch

```bash
# Native binary (recommended)
curl -fsSL https://claude.ai/install.sh | sh

# npm (any OS)
npm install -g @anthropic-ai/claude-code

# Verify
claude --version
```

```bash
claude                      # start interactive session
claude "explain this repo"  # start with an initial prompt
claude -p "query"           # one-shot query, then exit (scriptable)
cat file | claude -p "query"  # pipe content in
claude -c                   # continue most recent conversation in this directory
claude -c -p "query"        # continue, one-shot
claude -r "<session>" "q"   # resume a session by ID or name
claude update                # update Claude Code itself
claude install [version]     # install/reinstall a specific binary version
```

### Account & background-session subcommands
| Command | Does |
|---|---|
| `claude auth login` / `logout` / `status` | sign in/out, check auth |
| `claude agents` | open the **agent view** — monitor/dispatch parallel background sessions |
| `claude attach <id>` | attach to a background session |
| `claude daemon status` / `claude daemon stop --any` | inspect/stop the background-session supervisor |
| `claude logs <id>` | print output from a background session |
| `claude mcp` | configure MCP servers |
| `claude plugin` (alias `plugins`) | manage plugins |
| `claude project purge [path]` | wipe local state (transcripts, logs, history) for a project |
| `claude remote-control` | start a Remote Control server (control from claude.ai/app) |
| `claude respawn <id>` / `claude stop <id>` (or `kill`) / `claude rm <id>` | restart / stop / remove a background session |
| `claude setup-token` | generate a long-lived OAuth token for CI |
| `claude ultrareview [target]` | run a deep cloud code review non-interactively |
| `claude auto-mode defaults` / `claude auto-mode config` | print auto-mode classifier rules |

---

## 2. CLI flags (set at launch)

The full list is long; here are the ones people actually use. (`claude --help` doesn't list every flag — its absence there doesn't mean it doesn't exist.)

| Flag | What it does |
|---|---|
| `--model <name>` | `sonnet`, `opus`, `haiku`, `fable`, or a full model ID |
| `--effort <level>` | `low / medium / high / xhigh / max` |
| `--permission-mode <mode>` | `default / acceptEdits / plan / auto / dontAsk / bypassPermissions` |
| `--dangerously-skip-permissions` | skip all permission prompts (sandboxes/containers only) |
| `--add-dir <path...>` | grant file access to extra directories |
| `--worktree`, `-w <name>` | run in an isolated git worktree |
| `--continue`, `-c` | resume the last conversation here |
| `--resume`, `-r <id>` | resume a specific/named session |
| `--name`, `-n <name>` | name the session |
| `--print`, `-p` | non-interactive, scriptable mode |
| `--output-format text\|json\|stream-json` | shape of print-mode output |
| `--max-turns <n>` | cap agentic turns (print mode) |
| `--max-budget-usd <amt>` | hard $ cap on API spend (print mode) |
| `--allowedTools` / `--disallowedTools` | allow/deny rules for tools |
| `--tools "Bash,Edit,Read"` | restrict which built-in tools are even available |
| `--mcp-config <file>` / `--strict-mcp-config` | load MCP servers from file / use only those |
| `--system-prompt` / `--system-prompt-file` | **replace** the default system prompt |
| `--append-system-prompt` / `--append-system-prompt-file` | **append** to the default system prompt |
| `--bare` | minimal/fast startup — skips hooks, skills, plugins, MCP, CLAUDE.md |
| `--safe-mode` | disable all customizations for troubleshooting (different from `--bare`) |
| `--settings <file\|json>` | override settings.json values for this session |
| `--fallback-model <a,b>` | auto-fallback chain if the primary model is unavailable |
| `--from-pr <num/url>` | resume the session linked to a PR |
| `--bg` | launch as a detached background agent immediately |
| `--remote "task"` | create a Claude Code **web** session on claude.ai |
| `--debug ["categories"]` | debug logging, e.g. `--debug "api,mcp"` |
| `--verbose` | full turn-by-turn logging |

---

## 3. In-session slash commands

Type `/` to see everything available to you (filtered by plan/platform/version), or `/` + letters to filter. A slash command is only recognized at the **start** of a message.

### Setup & project memory
| Command | Purpose |
|---|---|
| `/init` | generate a starter `CLAUDE.md` |
| `/memory` | edit CLAUDE.md, manage auto-memory |
| `/agents` | manage subagent configs |
| `/mcp` | manage MCP server connections |
| `/permissions` (alias `/allowed-tools`) | allow/ask/deny rules for tools |
| `/config` (alias `/settings`) | open settings UI, or `key=value` to set directly |
| `/add-dir <path>` | grant file access to another directory for this session |
| `/cd <path>` | move the session's working directory |

### Context & session management
| Command | Purpose |
|---|---|
| `/clear` (aliases `/reset`, `/new`) | new conversation, empty context (keeps project memory) |
| `/compact [instructions]` | summarize conversation to free context, optionally focused |
| `/context [all]` | visualize context-window usage |
| `/btw <question>` | side question that doesn't pollute main context |
| `/rewind` (aliases `/checkpoint`, `/undo`) | roll back code/conversation to a checkpoint |
| `/resume [session]` (alias `/continue`) | resume a past conversation |
| `/branch [name]` | fork the conversation to try a different direction |
| `/fork <directive>` | spawn a background subagent that inherits full history |
| `/rename [name]` | rename the session |
| `/export [filename]` | export conversation as plain text |
| `/copy [N]` | copy last (or Nth-last) response to clipboard |
| `/recap` | one-line summary of the session so far |

### Model & reasoning
| Command | Purpose |
|---|---|
| `/model [name]` | switch model (arrow keys adjust effort where supported) |
| `/effort [level\|auto]` | `low/medium/high/xhigh/max`; `ultracode` combines xhigh + auto-orchestration |
| `/fast [on\|off]` | toggle fast mode |
| `/advisor [model\|off]` | consult a second model for guidance at key moments |

### Shipping / git workflow
| Command | Purpose |
|---|---|
| `/diff` | interactive diff viewer (uncommitted + per-turn) |
| `/code-review [level] [--fix] [--comment] [target]` | review diff for bugs/cleanups; `--fix` applies them, `ultra` = deep cloud review |
| `/simplify [target]` | cleanup-only review (no bug hunting) |
| `/security-review` | security-focused diff scan |
| `/review [PR]` | local PR review |
| `/install-github-app` | set up Claude's GitHub Actions integration |
| `/autofix-pr [prompt]` | spawn a web session that auto-fixes CI failures/review comments |

### Parallel / background work
| Command | Purpose |
|---|---|
| `/batch <instruction>` | decompose a large change into units, run each in its own worktree |
| `/background` (alias `/bg`) | detach session to run in background |
| `/tasks` (alias `/bashes`) | view/manage background tasks |
| `/goal <condition>` | Claude keeps working autonomously until the condition is met |
| `/loop [interval] [prompt]` | run a prompt repeatedly on a schedule |
| `/schedule` (alias `/routines`) | cloud-run scheduled routines |
| `/workflows` | watch/pause/resume bundled multi-agent workflows |

### Diagnostics
| Command | Purpose |
|---|---|
| `/doctor` | diagnose install/config issues (press `f` to auto-fix) |
| `/debug [description]` | enable debug logging, troubleshoot |
| `/status` | version, model, account, connectivity |
| `/usage` (aliases `/cost`, `/stats`) | session cost & plan usage |
| `/feedback` (aliases `/bug`, `/share`) | report a bug with session context |
| `/heapdump` | memory snapshot for high-memory issues |

### Misc / quality-of-life
| Command | Purpose |
|---|---|
| `/help` | list commands |
| `/skills` | list available skills (press `t` to sort by token cost) |
| `/plugin` | manage plugins |
| `/theme`, `/color`, `/keybindings` | cosmetic & input customization |
| `/ide` | manage IDE integration |
| `/desktop` (alias `/app`) | continue session in the desktop app |
| `/teleport` (alias `/tp`) | pull a web session into the terminal |
| `/remote-control` (alias `/rc`) | control this session from claude.ai/app |
| `/voice [hold\|tap\|off]` | voice dictation |
| `/insights` | analyze your own usage patterns/friction points |
| `/team-onboarding` | generate a teammate ramp-up doc from your usage history |

**MCP servers can add their own commands**, auto-discovered as `/mcp__<server>__<prompt>`.

---

## 4. Custom commands (your own slash commands)

Custom commands have been unified into **Skills**. A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy` — old `.claude/commands/` files still work, skills just support more.

**Minimal skill:**
```yaml
~/.claude/skills/test-all/SKILL.md
---
description: Runs all tests and linters
allowed-tools: Bash(npm test:*), Bash(npm run:*)
---
Run npm test $ARGUMENTS, then npm run lint and npm run typecheck.
Summarize all results.
```
Typing `/test-all auth` sends that prompt with `$ARGUMENTS` → `auth`.

**Key frontmatter fields:** `description`, `argument-hint`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context: fork` (run as a subagent), `agent` (which subagent type), `disable-model-invocation: true` (only *you* can trigger it — good for `/deploy`), `user-invocable: false` (only Claude can trigger it — background knowledge).

**Substitutions:** `$ARGUMENTS`, `$ARGUMENTS[N]` / `$N` (positional), `${CLAUDE_SESSION_ID}`, `${CLAUDE_SKILL_DIR}`.

**Dynamic context injection** (the closest thing to a "secret" feature): a line like `` !`git diff HEAD` `` inside a skill file runs that shell command *before* Claude ever sees the prompt, and the output gets spliced in. So your skill arrives pre-loaded with live data.

Scopes: personal (`~/.claude/skills/`), project (`.claude/skills/`, committable to git), plugin, enterprise-managed. Project skill > personal > bundled, when names collide.

---

## 5. Keyboard shortcuts & special input prefixes

These work right in the prompt line:

| Input | Effect |
|---|---|
| `@path/to/file` | reference a file (autocompletes); `@https://...` fetches a URL |
| `!command` | run a shell command directly, output goes into context |
| `# note` | append a quick note straight to CLAUDE.md without opening it |
| `/command` | run a slash command |

| Key | Effect |
|---|---|
| `Shift+Tab` | cycle permission modes (default → acceptEdits → plan → auto → …) |
| `Esc` | stop Claude mid-response |
| `Esc` `Esc` | open rewind: scroll back and restore code and/or conversation to that point |
| `Ctrl+R` | search input history |
| `Ctrl+O` | toggle the transcript viewer |
| `Ctrl+G` | open external editor for the current input |
| `Tab` / `→` | accept an inline prompt suggestion |
| `Ctrl+C` / `Ctrl+D` | hard interrupt / exit — these are hardcoded and not rebindable |

Full shortcut set varies by platform/terminal — press `?` inside Claude Code to see what's active for you. Shortcuts are remappable via `/keybindings` → `~/.claude/keybindings.json`.

---

## 6. Configuration layers

| File / location | Scope |
|---|---|
| `CLAUDE.md` (project root) | project-specific instructions, loaded every session |
| `~/.claude/CLAUDE.md` | personal, global instructions |
| `.claude/settings.json` | project permissions, hooks, env vars, MCP servers |
| `~/.claude/settings.json` | personal defaults |
| `.claude/settings.local.json` | personal overrides for a project (not committed) |
| `.claude/skills/` / `~/.claude/skills/` | custom commands (see §4) |
| `.claude/agents/` | subagent definitions |
| `.mcp.json` | MCP server definitions |
| `~/.claude/keybindings.json` | custom keyboard shortcuts |

Example `settings.json` permission block:
```json
{
  "permissions": {
    "allow": ["Bash(git status:*)", "Bash(npm test:*)", "Read", "Edit"],
    "deny": ["Bash(rm -rf *:*)"]
  }
}
```

---

## 7. "Secret" features people actually miss

Nothing here is a hidden cheat code — just genuinely underused, documented functionality:

- **`/btw`** — ask a side question without it entering the main conversation's context or history.
- **`# quick note`** — instantly appends to CLAUDE.md, no file editing needed.
- **`!command` while something is running** — drop into a direct shell command mid-task.
- **Paste an image** directly into the prompt (screenshot a bug, paste a mockup) and ask about it.
- **`/goal`** — set a condition and Claude keeps working across turns autonomously until it's met, instead of you re-prompting each step.
- **Dynamic context injection** in skills (`` !`command` ``) — see §4.
- **`/fewer-permission-prompts`** — scans your own transcripts and writes an allowlist so you stop getting asked for things you always approve anyway.
- **`ultrathink`** keyword anywhere in a skill/prompt — requests deeper reasoning for that one task.
- **`claude --from-pr 123`** — jump straight into a session tied to an existing pull request.

---

**Primary sources:** `docs.claude.com/en/docs/claude-code/commands`, `.../cli-reference`, `.../slash-commands`, `.../interactive-mode`. Run `/help` or `claude --help` inside the tool for what's actually enabled on your install — coverage varies by plan, platform, and version.
