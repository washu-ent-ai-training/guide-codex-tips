<p align="center"><sub>Washington University in St. Louis</sub></p>

<h1 align="center">Codex Tips and Tricks</h1>

<p align="center"><b>Practical, verified tips for developers using OpenAI Codex: CLI, IDE extension, and Codex Cloud</b><br>WashU IT Enterprise AI</p>

> [!WARNING]
> **DRAFT.** Compiled from OpenAI's official documentation in December 2026 and still being reviewed. Codex changes
> quickly, so if something looks different, run `codex --help` or check the [official docs](https://learn.chatgpt.com/docs/codex/cli).
>
> **At WashU:** use only AI tools that are approved for your data and your intended use, and never put PHI, secrets,
> or restricted data into a coding agent. If you aren't sure whether a tool or account is approved, ask WashU IT first.

OpenAI's Codex docs have moved: links to `developers.openai.com/codex/...` now redirect to `learn.chatgpt.com/docs/...`.

## Contents

1. [Install and sign in](#1-install-and-sign-in)
2. [AGENTS.md: project instructions](#2-agentsmd-project-instructions)
3. [Approvals and sandboxing](#3-approvals-and-sandboxing)
4. [config.toml and profiles](#4-configtoml-and-profiles)
5. [Useful slash commands and shortcuts](#5-useful-slash-commands-and-shortcuts)
6. [Non-interactive use with `codex exec`](#6-non-interactive-use-with-codex-exec)
7. [MCP servers](#7-mcp-servers)
8. [Prompting patterns that work](#8-prompting-patterns-that-work)
9. [Code review](#9-code-review)
10. [Resuming and forking sessions](#10-resuming-and-forking-sessions)
11. [Safety: secrets, untrusted repos, prompt injection](#11-safety-secrets-untrusted-repos-prompt-injection)
12. [Cost and context hygiene](#12-cost-and-context-hygiene)
13. [Outdated advice to ignore](#13-outdated-advice-to-ignore)
14. [Templates in this repository](#templates-in-this-repository)

---

## 1. Install and sign in

Pick one install method. The `curl ... | sh` and `irm ... | iex` lines run OpenAI's install script; only run
them from the official URLs shown.

```bash
# macOS / Linux (standalone installer; run it again to update)
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# npm
npm install -g @openai/codex

# Homebrew
brew install --cask codex      # update: brew upgrade --cask codex
```

```powershell
# Windows (new PowerShell window)
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Then sign in from a project folder:

```bash
cd my-project
codex                 # first run walks you through sign-in
codex login           # or sign in explicitly (opens a browser)
codex login status    # check which method is active
codex logout
```

> [!IMPORTANT]
> **At WashU:** sign in with ChatGPT to the **WashU ChatGPT Edu workspace**, not a personal account or API key. A personal
> account isn't covered by WashU's agreements, even with your @wustl.edu email. See [Codex at WashU](https://github.com/washu-ent-ai-training/guide-codex-at-washu).

**Two ways to sign in:**

- **Sign in with ChatGPT.** Uses your ChatGPT plan's included Codex usage. This is **required for Codex Cloud**.
- **API key.** Billed at standard API rates. Good for CI. Pipe the key in rather than typing it on the command line:

  ```bash
  printenv OPENAI_API_KEY | codex login --with-api-key
  ```

**On a remote or headless machine (SSH, container):** use device-code login with `codex login --device-auth`.

**IDE extension:** install "Codex" (`openai.chatgpt`) from the VS Code Marketplace. In VS Code, Cursor or Windsurf,
click the Codex icon, or run **Codex: Open Codex Sidebar** from the Command Palette.

**Tips**

- Treat `~/.codex/auth.json` like a password. Never commit it or paste it anywhere. You can store credentials in your OS keychain instead (see the config template).
- Commit or stash your work before each Codex task, so you can always get back to a clean state.

## 2. AGENTS.md: project instructions

`AGENTS.md` is a README written for the agent. Codex reads it automatically before it starts working.

**Where Codex looks (in order):**

1. **Global:** `~/.codex/AGENTS.override.md`, or else `~/.codex/AGENTS.md`. Only the first non-empty one is used.
2. **Project:** starting at the repo root (usually the Git root), Codex walks **down** to your current directory. In each folder it uses at most **one** file: `AGENTS.override.md`, then `AGENTS.md`, then any names you list in `project_doc_fallback_filenames`.
3. **Merge:** the files are joined root-first. Files **closer to your current directory come later**, so their guidance wins.

```text
~/.codex/AGENTS.md            # your personal defaults
repo/AGENTS.md                # team-wide rules
repo/services/api/AGENTS.md   # rules just for the API service
```

**Good to know**

- Codex reads these files **once, at startup**. Restart Codex after you edit them.
- The combined files are capped at `project_doc_max_bytes`, which defaults to **32 KiB**. Anything past the cap is cut off.
- Run `/init` to generate a starter `AGENTS.md`, then **edit it**. The generated version is only a scaffold.
- Keep it short and concrete: repo layout, how to build, test and lint, conventions, "don't" rules, and what "done" means.
- When Codex makes the same mistake twice, ask it for a short retrospective and add a rule to `AGENTS.md`.
- If the file gets long, link to other files (for example `docs/code_review.md`) instead of pasting them in.

To check what Codex actually loaded:

```bash
codex --ask-for-approval never "Summarize the current instructions."
```

A starter is in [`templates/AGENTS.md`](templates/AGENTS.md).

**One file for every agent.** `AGENTS.md` is Codex's native file *and* a cross-tool standard: Claude Code (through
`@AGENTS.md` in `CLAUDE.md`), GitHub Copilot, and others read it too. If your team uses more than one AI tool, keep
your shared rules here. See the [AGENTS.md guide](https://github.com/washu-ent-ai-training/guide-agents-md).

## 3. Approvals and sandboxing

Codex has **two separate controls**:

| Control | Question it answers | Values |
|---|---|---|
| **Sandbox mode** | What *can* Codex technically do? | `read-only`, `workspace-write`, `danger-full-access` |
| **Approval policy** | When must Codex *ask you* first? | `on-request`, `never`, or a `granular` table |

**Default ("Auto" preset):** `workspace-write` + `on-request`. Codex can read files, edit files and run commands
**inside your workspace**. It must ask before it edits anything outside the workspace or uses the network.
**Network access is off by default.**

```bash
# Default: edit and run inside the repo, ask for anything else
codex --sandbox workspace-write --ask-for-approval on-request

# Look but don't touch (good for exploring or planning)
codex --sandbox read-only --ask-for-approval on-request

# Read-only CI job that never prompts
codex exec --sandbox read-only --ask-for-approval never "..."

# Give write access to one more folder (better than full access)
codex --add-dir ../shared-lib
```

- Use `/permissions` to switch modes mid-session, and `/status` to see the current mode and writable folders.
- Even in `workspace-write`, these folders stay **read-only**: `.git`, `.codex`, `.agents` and `.aws`.
- `--dangerously-bypass-approvals-and-sandbox` (alias `--yolo`) turns off **both** the sandbox and approvals. Use it only inside a throwaway VM or container that you treat as the security boundary.
- To turn on network access for `workspace-write`:

  ```toml
  [sandbox_workspace_write]
  network_access = true
  ```

- To test what the sandbox allows, run a command through it yourself:

  ```bash
  codex sandbox macos --log-denials -- ls ~      # or: codex sandbox linux -- ...
  ```

- **Rules (experimental):** Starlark files in `~/.codex/rules/*.rules` allow, prompt for, or forbid particular commands by prefix. Choosing "always allow" in the TUI writes to `~/.codex/rules/default.rules`.

## 4. config.toml and profiles

**Where config lives**

- User: `~/.codex/config.toml` (shared by the CLI, IDE extension and desktop app)
- Project: `.codex/config.toml` in a repo. This is **only loaded if you trust the project.**
- Profiles: `~/.codex/<name>.config.toml`, selected with `--profile <name>`

**Precedence (highest wins):** CLI flags and `-c` overrides, then project config (trusted projects only), then the
profile, then user config, then system config, then built-in defaults.

```toml
# ~/.codex/config.toml (a few high-value keys)
approval_policy        = "on-request"
sandbox_mode           = "workspace-write"
model_reasoning_effort = "medium"   # levels depend on the model
web_search             = "cached"   # cached (default) | indexed | live | disabled
```

**One-off overrides:**

```bash
codex -c model_reasoning_effort=high
codex --model <model-name>        # or pick interactively with /model
```

**Profiles are separate files** (this changed in Codex 0.134.0):

```toml
# ~/.codex/readonly.config.toml
sandbox_mode    = "read-only"
approval_policy = "on-request"
```

```bash
codex --profile readonly
codex exec --profile readonly "explain the auth flow"
```

**Trust per project:**

```toml
[projects."/home/me/code/some-cloned-repo"]
trust_level = "untrusted"   # commands need approval; project config is skipped
```

**Debugging config:** `/debug-config` shows which layer set each value, and `codex doctor` runs a health check.
A conservative starter is in [`templates/config.toml`](templates/config.toml).

## 5. Useful slash commands and shortcuts

| Command | What it's for |
|---|---|
| `/init` | Generate a starter `AGENTS.md` |
| `/plan` | Plan mode: gather context and propose a plan before coding (also **Shift+Tab**) |
| `/permissions` | Switch between Auto, Read Only, or a custom profile |
| `/status` | Model, approval policy, writable folders, and context used |
| `/model` | Change the model and reasoning effort, e.g. `/model --reasoning=high` |
| `/diff` | Show the Git diff, including untracked files |
| `/review` | Run a dedicated code review (see section 9) |
| `/compact` | Summarize the chat so far to free up context |
| `/new`, `/clear` | Start a fresh chat |
| `/resume`, `/fork` | Pick up an old chat, or branch the current one |
| `/side` | Ask a quick side question without cluttering the main chat |
| `/mention <path>` | Attach a file (or type `@` to search for files) |
| `/mcp` | List MCP tools (`/mcp verbose` for diagnostics) |
| `/skills` | Browse and use skills |
| `/usage` | See how much of your plan's usage you've spent |

**Keyboard tricks**

- **Enter** while Codex is working **steers** the current turn. **Tab** **queues** your message for the next turn.
- **Esc Esc** (with an empty composer) edits your previous message and forks the chat from that point.
- **Ctrl+R** searches your prompt history.
- Start a line with `!` to run a shell command yourself (it still runs under the current sandbox).

## 6. Non-interactive use with `codex exec`

`codex exec` (short form `codex e`) runs a task and exits. Progress goes to stderr; **only the final message goes to
stdout**, so it pipes cleanly.

```bash
codex exec "summarize the repo structure and list the top 5 risky areas"
codex exec "generate release notes for the last 10 commits" | tee NOTES.md

# Pipe in context: the argument is the instruction, stdin is extra input
git diff main | codex exec "explain this change for a reviewer"
```

**Key facts and flags**

- `codex exec` runs **read-only by default**. Add `--sandbox workspace-write` if it needs to edit files.
- `--json` streams JSON Lines events, including token usage.
- `-o result.md` (`--output-last-message`) writes the final message to a file.
- `--output-schema schema.json` makes the final answer match a JSON Schema.
- `--ephemeral` skips saving the session to disk.
- It refuses to run outside a Git repo unless you pass `--skip-git-repo-check`.
- Project config and project MCP servers load only for **trusted** projects.

```bash
codex exec "Extract project metadata" --output-schema ./schema.json -o ./meta.json

# Two-step pipeline
codex exec "review the change for race conditions"
codex exec resume --last "fix the race conditions you found"
```

**In CI:** for GitHub Actions, use [`openai/codex-action`](https://github.com/openai/codex-action), which keeps your
API key behind a proxy. Elsewhere, set `CODEX_API_KEY` **only for the one command that needs it**, never as a
job-wide variable in a job that runs repository code.

## 7. MCP servers

MCP (Model Context Protocol) connects Codex to outside tools such as docs search, issue trackers and browsers.
At WashU, use only MCP servers WashU has enabled or that you fully trust, and pin versions for local servers.

```bash
codex mcp add my-tool -- npx -y some-mcp-server@1.2.3     # pin an exact version
codex mcp list
codex mcp login <server-name>     # OAuth, HTTP servers only
```

Or in `config.toml`:

```toml
[mcp_servers.docs]
url                  = "https://mcp.example.com/mcp"
bearer_token_env_var = "DOCS_MCP_TOKEN"   # read the token from env, never hard-code it
enabled_tools        = ["search"]         # allow list
default_tools_approval_mode = "prompt"
```

- Start with **one or two** servers that save you real work. Every server adds context to every message.
- Use `enabled_tools` / `disabled_tools` to expose only the tools you need.
- Servers defined in a project's config can run commands **outside the sandbox**, which is another reason to trust only repos you know.

## 8. Prompting patterns that work

**Use the four-part prompt** (from OpenAI's best-practices guide):

```text
Goal:        What should change?
Context:     Relevant files/folders/errors (use @file mentions).
Constraints: Conventions, APIs that must not change, safety rules.
Done when:   Tests pass / bug no longer reproduces / behavior X works.
```

**Plan first for anything non-trivial.** Use `/plan`, or ask Codex to interview you:

```text
Before writing code, ask me clarifying questions and challenge my assumptions.
Then propose a step-by-step plan. Don't edit files yet.
```

**Give a way to reproduce the bug, and ask for small diffs:**

```text
Bug: Saving settings shows "Saved" but the toggle resets on refresh.
Repro: npm run dev → /settings → toggle "Enable alerts" → Save → refresh.
Constraints: Don't change the API shape. Keep the fix minimal; add a regression test.
Start by reproducing the bug, then propose a patch and run checks.
```

**More habits**

- Tell Codex how to run the build and tests (put this in `AGENTS.md`), so it can check its own work.
- Keep one chat per piece of work. Fork only when the work really branches off.
- Pass a screenshot with `codex --image error.png "..."`, or paste one into the composer.
- Use higher reasoning effort for hard debugging and lower effort for small, well-defined edits.

## 9. Code review

**Locally (CLI or IDE):** type `/review` and choose to review against a base branch, uncommitted changes, a commit,
or with custom instructions. Review **reports findings without changing your working tree**.

From scripts, `codex review` offers the same options; run `codex review --help` for the flags.

**On GitHub:** once Codex code review is enabled for the repo, comment on a pull request:

```text
@codex review
@codex review for security vulnerabilities and security concerns
```

**Tip:** write your team's review checklist in `code_review.md` and reference it from `AGENTS.md`. Always check each
finding against the actual diff and tests before acting on it.

## 10. Resuming and forking sessions

```bash
codex resume              # pick from recent chats in this directory
codex resume --last       # jump straight back into the most recent one
codex resume --all        # search across all directories
codex fork --last         # branch a past chat into a new one
codex exec resume --last "continue with step 2"
```

Inside the TUI, `/resume` opens a picker, `/fork` branches the current chat, and `/rename` names it.

## 11. Safety: secrets, untrusted repos, prompt injection

**Secrets**

- By default, Codex passes **all** your environment variables to the commands it runs. To drop variables whose names contain `KEY`, `SECRET` or `TOKEN`, set `ignore_default_excludes = false`, and consider `inherit = "core"`. Both are in the config template.
- Keep API keys in environment variables or a secrets manager. Never put them in `AGENTS.md`, prompts or committed config.

**Untrusted repos** (cloned from strangers, code from unknown sources)

- Open them in `read-only` mode first, or mark them `trust_level = "untrusted"`. Untrusted projects don't load project config, hooks, rules or project MCP servers.
- Don't use `--yolo` or `danger-full-access` on your own machine. If you need it, use a disposable container, and remember anything inside it (including credentials) could be exposed.

**Prompt injection**

- Web pages, issues, READMEs and tool output can contain hidden instructions like "run `curl ... | sh`".
- Keep network access off unless you need it, and allow only specific domains when you do.
- The default `web_search = "cached"` returns pre-indexed results rather than live pages, which lowers exposure. Treat all web results as untrusted.
- Read every command Codex asks to approve. Approval prompts are your last line of defense.

**Version control is your safety net:** work on a branch, keep `git status` clean before a task, commit often, and
review diffs like any pull request.

## 12. Cost and context hygiene

- **Keep prompts tight**, and point at the relevant files instead of the whole repo.
- **Say how long the output should be** and what format, and separate required work from nice-to-haves.
- **Keep `AGENTS.md` small.** Use nested files so only relevant guidance loads.
- **Turn off MCP servers you aren't using.**
- Use `/compact` in long chats and `/new` when you switch tasks. Check `/status` and `/usage`.
- API-key usage is billed at API rates; signing in with ChatGPT uses your plan's included usage.

## 13. Outdated advice to ignore

| Old advice | Current state |
|---|---|
| `approval_policy = "untrusted"` | **Removed.** It can stop Codex from starting. Use `on-request`, or a per-project `trust_level = "untrusted"`. |
| `approval_policy = "on-failure"` | **Deprecated.** Use `on-request` (interactive) or `never` (non-interactive). |
| `codex exec --full-auto` | **No longer supported.** Use `--sandbox workspace-write`. |
| `[profiles.name]` tables + `profile = "name"` | **Ignored since 0.134.0.** Use `~/.codex/name.config.toml` files. |
| Custom prompts in `~/.codex/prompts` | **Deprecated.** Use **skills** (`~/.agents/skills`, or `.agents/skills` in a repo). |
| Links to `developers.openai.com/codex` | These redirect to `learn.chatgpt.com/docs`. |

## Templates in this repository

| File | What it is |
|---|---|
| [`templates/AGENTS.md`](templates/AGENTS.md) | Starter project instructions: commands, conventions, boundaries, definition of done |
| [`templates/config.toml`](templates/config.toml) | Conservative `~/.codex/config.toml`: workspace-write sandbox, on-request approvals, secrets kept out of commands |

## Sources

Official OpenAI documentation, read December 2026:
[CLI](https://learn.chatgpt.com/docs/codex/cli) ·
[Authentication](https://learn.chatgpt.com/docs/auth) ·
[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) ·
[Approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) ·
[Rules](https://learn.chatgpt.com/docs/agent-configuration/rules) ·
[Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) ·
[Advanced config](https://learn.chatgpt.com/docs/config-file/config-advanced) ·
[Config reference](https://learn.chatgpt.com/docs/config-file/config-reference) ·
[Commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli) ·
[Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode) ·
[MCP](https://learn.chatgpt.com/docs/extend/mcp) ·
[Code review](https://learn.chatgpt.com/docs/code-review) ·
[Prompting](https://learn.chatgpt.com/docs/prompting) ·
[Best practices](https://learn.chatgpt.com/guides/best-practices) ·
[Cloud](https://learn.chatgpt.com/docs/cloud) ·
[IDE](https://learn.chatgpt.com/docs/codex/ide) ·
[Pricing](https://learn.chatgpt.com/docs/pricing) ·
[github.com/openai/codex](https://github.com/openai/codex)

---

<p align="center"><sub><b>DRAFT</b> · WashU IT Enterprise AI · Washington University in St. Louis<br>
Not affiliated with or endorsed by OpenAI. Read-only. For WashU internal use; see <a href="LICENSE">LICENSE</a>.</sub></p>
