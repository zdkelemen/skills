---
name: add-atlassian-mcp
description: >-
  Set up the Atlassian MCP server connecting any agent CLI (Claude Code, Codex
  CLI, Gemini CLI, Antigravity CLI, opencode, and others) to any Jira and/or
  Confluence instance — Cloud (email + API token) or Data Center/Server
  (Personal Access Tokens). CLI- and LLM-independent; portable across Windows,
  macOS, and Linux; supports a uvx or Docker runtime. Use when the user wants to
  add/configure/repair the Jira and/or Confluence MCP servers, gets "no jira
  tools / MCP not connected", or is onboarding a machine.
---

# Add the Jira + Confluence MCP server (any instance, any agent CLI)

A **single** `mcp-atlassian` server connects an agent CLI to Jira and/or
Confluence. It works against **Atlassian Cloud** (`*.atlassian.net`) and
**Data Center / Server** (self-hosted), using the credential type that matches the
deployment. This skill is generic — you supply the URLs and credentials.

This server is **CLI- and LLM-independent**: it speaks the standard Model Context
Protocol over stdio, so the same server works with **Claude Code, Codex CLI,
Gemini CLI, Antigravity CLI, opencode**, and any other MCP-capable client. Only the
*file or command each tool uses to register a server* differs — the server itself is
identical.

## The portability principle (read this first)

`mcp-atlassian` takes **all** its configuration from **environment variables**. A
stdio MCP server also **inherits the environment of the agent process that spawns
it**, and any config `env` block is layered on top. We split the values along the
**secret boundary**, which is what makes one recipe work in every CLI:

1. **Secrets → the OS environment.** Set the **token(s)** as persistent OS env vars.
   The spawned server inherits them, so the tokens **never touch a config file**.
2. **Non-secrets → literal values in the config.** Put the **URLs** (and, for Cloud,
   the **username/email**) verbatim in each tool's config `env` block.

The key point: the config holds **literal strings, never `${VAR}` placeholders**.
That dodges the biggest portability trap — Claude Code and Gemini expand `${VAR}`
inside `env` values, but **Codex's TOML `env` table does not**, and other clients
vary. Literal values need no expansion anywhere, and the secrets ride in via OS-env
inheritance, so the exact same config shape works across every tool.

> One server, both products. Provide both products' values for the combined setup,
> or omit one product's values to run the other only.

## Which credentials? Cloud vs Data Center

| | **Cloud** (`*.atlassian.net`) | **Data Center / Server** (self-hosted) |
|---|---|---|
| Auth | API token + account email | Personal Access Token (PAT) |
| Secret env var | `JIRA_API_TOKEN`, `CONFLUENCE_API_TOKEN` | `JIRA_PERSONAL_TOKEN`, `CONFLUENCE_PERSONAL_TOKEN` |
| Non-secret env (in config) | `JIRA_URL`, `JIRA_USERNAME`, `CONFLUENCE_URL`, `CONFLUENCE_USERNAME` | `JIRA_URL`, `CONFLUENCE_URL` |
| Typical URLs | `https://<site>.atlassian.net` and `https://<site>.atlassian.net/wiki` | `https://jira.example.com` and `https://confluence.example.com` |
| Create token at | id.atlassian.com → **Security → API tokens** | instance → avatar → **Personal Access Tokens** |

The email/username is **not secret**, so it goes in the config `env` block next to
the URLs; only the API token / PAT is a secret and goes in the OS env. This keeps the
same elegant split for both deployment types.

## Step 0 — Ask the deployment, credentials, runtime, OS, and CLI

Ask the user (use `AskUserQuestion` if available):

1. **Cloud or Data Center/Server?** (Determines credential type — see the table.)
2. **The instance URL(s)** — the Jira base URL and/or the Confluence base URL.
   (Cloud Confluence ends in `/wiki`.)
3. **Which agent CLI** — Claude Code, Codex, Gemini, Antigravity, or
   "other / multiple"? (Determines which file/command to use in the *Register* step.)
4. **Which runtime** — **uvx** (lightweight; runs the published Python package
   directly; needs `uv`/`uvx`) or **Docker** (isolated container; needs the daemon
   running)?

Detect the OS so you pick the right install/env/quoting commands:

```bash
# Linux/macOS shell
uname -s
```
```powershell
# PowerShell (works on Windows PowerShell 5.1 and PowerShell 7+)
if ($PSVersionTable.PSVersion.Major -le 5 -or $IsWindows) { 'Windows' } else { 'Linux/macOS' }
```
> Note: `$IsWindows` is empty on **Windows PowerShell 5.1** (it only exists in
> PowerShell 7+), so use the check above rather than `$IsWindows` alone.

Throughout the rest of this skill, substitute your own values:
`<JIRA_URL>`, `<CONFLUENCE_URL>`, and either the **PAT** (Data Center) or the
**email + API token** (Cloud).

---

## Step 1 — Token(s) as OS environment variables (all CLIs, all OSes, both runtimes)

Set the secret **token(s)** as **persistent OS environment variables** (the URLs and
the Cloud username are not secret and go in the config in Step 4, not here). A token
must never be pasted into a config file. ⚠️ **Restart the shell / the agent CLI after
setting env vars** — a process already running won't see them.

Use the variable names that match your deployment:
- **Data Center:** `JIRA_PERSONAL_TOKEN`, `CONFLUENCE_PERSONAL_TOKEN`
- **Cloud:** `JIRA_API_TOKEN`, `CONFLUENCE_API_TOKEN`

The examples below use the Data Center names; swap in the Cloud names if that's your
deployment.

**Windows (User scope, persistent):**
```powershell
[Environment]::SetEnvironmentVariable('JIRA_PERSONAL_TOKEN','<jira-token>','User')
[Environment]::SetEnvironmentVariable('CONFLUENCE_PERSONAL_TOKEN','<confluence-token>','User')
```

**Linux/macOS (persistent — append to the rc file for the login shell):**
macOS has defaulted to **zsh** since Catalina (10.15), so its login shell sources
`~/.zshrc`, not `~/.bashrc`. Pick the rc file from `$SHELL` so the export lands where
the shell will actually read it:
```bash
case "$SHELL" in *zsh) RC=~/.zshrc;; *bash) RC=~/.bashrc;; *) RC=~/.profile;; esac
{
  echo 'export JIRA_PERSONAL_TOKEN="<jira-token>"'
  echo 'export CONFLUENCE_PERSONAL_TOKEN="<confluence-token>"'
} >> "$RC"
source "$RC"
```
> macOS GUI-launched apps (an IDE-spawned CLI, a `.app`) don't source `~/.zshrc` at
> all. If the agent runs inside such an app and can't see the tokens, set them for the
> GUI session too: `launchctl setenv JIRA_PERSONAL_TOKEN "<jira-token>"` (and the same
> for the Confluence token), then restart the app. For a permanent GUI-scope value,
> prefer the Docker runtime (tokens forwarded explicitly) or an absolute command path
> so nothing depends on the login shell.

Verify they are set without printing the secrets:
```powershell
'JIRA_PERSONAL_TOKEN','CONFLUENCE_PERSONAL_TOKEN' | ForEach-Object {
  $v=[Environment]::GetEnvironmentVariable($_,'User')
  "{0} -> {1}" -f $_, $(if($v){"set (len $($v.Length))"}else{"(EMPTY)"}) }
```
```bash
# Portable across bash and zsh (no ${!v} indirect expansion — that's a bashism
# and breaks under macOS's default zsh):
for v in JIRA_PERSONAL_TOKEN CONFLUENCE_PERSONAL_TOKEN; do
  val=$(eval "printf '%s' \"\$$v\"")
  if [ -n "$val" ]; then echo "$v -> set (len ${#val})"; else echo "$v -> (EMPTY)"; fi; done
```

---

## Step 2 — Install the runtime

### Option A — uvx
```powershell
# Windows
(Get-Command uvx -ErrorAction SilentlyContinue).Source   # check
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
```bash
# Linux/macOS
command -v uvx || curl -LsSf https://astral.sh/uv/install.sh | sh
```
Installs to `~/.local/bin/uvx` (Linux/macOS) or `%USERPROFILE%\.local\bin\uvx.exe`
(Windows). Smoke test: `uvx mcp-atlassian --help` (first run downloads the package).

**On Windows, resolve the absolute uvx path** — a fresh shell or a GUI-launched CLI
may not have `~/.local/bin` on `PATH`, and config files can't expand `~`. Never
hardcode a username:
```powershell
$uvx = (Get-Command uvx -EA SilentlyContinue).Source
if (-not $uvx) { $uvx = "$env:USERPROFILE\.local\bin\uvx.exe" }
$uvx   # use this exact value as the "command" below
```
```bash
# Linux/macOS: plain 'uvx' is fine once ~/.local/bin is on PATH, or resolve it:
command -v uvx || echo "$HOME/.local/bin/uvx"
```

### Option B — Docker
Docker installed and the daemon running (`docker version`). Pull the image once:
`docker pull ghcr.io/sooperset/mcp-atlassian:latest`. The container does **not**
inherit host env automatically, so in the args: pass each **non-secret** (URLs, and
Cloud username) as a literal `-e NAME=value` flag, and **forward** each **token**
with a bare `-e NAME` flag (no `=value`) — see the canonical definitions below.

---

## Step 3 — The canonical server definition

Every CLI registers the same logical server: command + args, plus the **non-secret**
values as `env`. The token(s) are *not* listed — they arrive via OS-env inheritance
(Step 1).

**Data Center, uvx runtime:**
- command: `uvx` (Windows: the absolute `$uvx` path from Step 2)
- args: `["mcp-atlassian"]`
- env: `JIRA_URL=<JIRA_URL>`, `CONFLUENCE_URL=<CONFLUENCE_URL>`

**Cloud, uvx runtime:** same, plus the usernames:
- env: `JIRA_URL=<JIRA_URL>`, `JIRA_USERNAME=<email>`,
  `CONFLUENCE_URL=<CONFLUENCE_URL>`, `CONFLUENCE_USERNAME=<email>`

**Data Center, Docker runtime** (URLs literal, tokens forwarded):
- command: `docker`
- args: `["run","-i","--rm","-e","JIRA_URL=<JIRA_URL>","-e","CONFLUENCE_URL=<CONFLUENCE_URL>","-e","JIRA_PERSONAL_TOKEN","-e","CONFLUENCE_PERSONAL_TOKEN","ghcr.io/sooperset/mcp-atlassian:latest"]`

**Cloud, Docker runtime** (URLs + usernames literal, API tokens forwarded):
- args: `["run","-i","--rm","-e","JIRA_URL=<JIRA_URL>","-e","JIRA_USERNAME=<email>","-e","CONFLUENCE_URL=<CONFLUENCE_URL>","-e","CONFLUENCE_USERNAME=<email>","-e","JIRA_API_TOKEN","-e","CONFLUENCE_API_TOKEN","ghcr.io/sooperset/mcp-atlassian:latest"]`

> Self-signed/internal CA TLS errors (common on Data Center) from inside the
> container? Add literal `-e JIRA_SSL_VERIFY=false -e CONFLUENCE_SSL_VERIFY=false`
> flags to the docker args (uvx: add them to the `env` block).

---

## Step 4 — Register the server with your CLI

Do **one** of the following, matching the CLI chosen in Step 0. Each example shows
the **Data Center uvx** form; for Cloud add the `*_USERNAME` env entries, and for
Docker swap in the docker `command`/`args` from Step 3.

### Claude Code
Use `claude mcp add` (NOT `add-json` — inline JSON breaks on Windows PowerShell,
which strips embedded `"`). Pass the literal non-secrets with `-e`; the tokens are
inherited from the OS env, so they are **not** passed here. The `-e` values are
literal (no `${VAR}`), so this is identical in bash and PowerShell:
```bash
# Data Center, uvx — bash; on Windows use the absolute $uvx path in place of `uvx`
claude mcp add jira -s user \
  -e JIRA_URL=<JIRA_URL> \
  -e CONFLUENCE_URL=<CONFLUENCE_URL> \
  -- uvx mcp-atlassian
```
```bash
# Cloud, uvx — add the usernames
claude mcp add jira -s user \
  -e JIRA_URL=<JIRA_URL> -e JIRA_USERNAME=<email> \
  -e CONFLUENCE_URL=<CONFLUENCE_URL> -e CONFLUENCE_USERNAME=<email> \
  -- uvx mcp-atlassian
```
```bash
# Data Center, docker
claude mcp add jira -s user -- docker run -i --rm \
  -e JIRA_URL=<JIRA_URL> -e CONFLUENCE_URL=<CONFLUENCE_URL> \
  -e JIRA_PERSONAL_TOKEN -e CONFLUENCE_PERSONAL_TOKEN \
  ghcr.io/sooperset/mcp-atlassian:latest
```
Inspect/replace: `claude mcp list`, `claude mcp get jira`, `claude mcp remove jira -s user`.

### Codex CLI
Edit `~/.codex/config.toml` (or project `.codex/config.toml`) and add a TOML table.
The literal non-secrets go in the `env` table; the tokens are inherited from the OS
env — this is exactly why we keep `${VAR}` out of the config (Codex's `env` table does
**not** expand it):
```toml
[mcp_servers.jira]
command = "uvx"                 # Windows: full path, e.g. "C:\\Users\\you\\.local\\bin\\uvx.exe"
args    = ["mcp-atlassian"]
[mcp_servers.jira.env]
JIRA_URL       = "<JIRA_URL>"
CONFLUENCE_URL = "<CONFLUENCE_URL>"
# Cloud only — also add:
# JIRA_USERNAME       = "<email>"
# CONFLUENCE_USERNAME = "<email>"

# docker variant (Data Center):
# command = "docker"
# args = ["run","-i","--rm","-e","JIRA_URL=<JIRA_URL>","-e","CONFLUENCE_URL=<CONFLUENCE_URL>","-e","JIRA_PERSONAL_TOKEN","-e","CONFLUENCE_PERSONAL_TOKEN","ghcr.io/sooperset/mcp-atlassian:latest"]
```

### Gemini CLI
Edit `~/.gemini/settings.json` (or project `.gemini/settings.json`) and add to
`mcpServers`:
```json
{
  "mcpServers": {
    "jira": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "<JIRA_URL>",
        "CONFLUENCE_URL": "<CONFLUENCE_URL>"
      }
    }
  }
}
```
> Cloud: add `"JIRA_USERNAME": "<email>"` and `"CONFLUENCE_USERNAME": "<email>"` to
> the `env` block.

### Antigravity CLI
Edit the CLI config `~/.gemini/antigravity-cli/mcp_config.json` (the shared
IDE+CLI file is `~/.gemini/config/mcp_config.json`). Same `mcpServers` JSON shape
as Gemini:
```json
{
  "mcpServers": {
    "jira": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "<JIRA_URL>",
        "CONFLUENCE_URL": "<CONFLUENCE_URL>"
      }
    }
  }
}
```
After saving, hit **refresh** in the Installed MCP Servers section.

### opencode
Edit `opencode.json` in the project root (or global
`~/.config/opencode/opencode.json`). opencode uses a different shape: an `mcp`
key, `type: "local"`, and a single `command` **array** (command + args combined):
```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "jira": {
      "type": "local",
      "command": ["uvx", "mcp-atlassian"],
      "enabled": true,
      "environment": {
        "JIRA_URL": "<JIRA_URL>",
        "CONFLUENCE_URL": "<CONFLUENCE_URL>"
      }
    }
  }
}
```
A `local` server inherits the OS environment (so the tokens arrive automatically);
the literal non-secrets go in `environment` (Cloud: add the two `*_USERNAME` keys).
Docker variant: set `"command"` to
`["docker","run","-i","--rm","-e","JIRA_URL=<JIRA_URL>","-e","CONFLUENCE_URL=<CONFLUENCE_URL>","-e","JIRA_PERSONAL_TOKEN","-e","CONFLUENCE_PERSONAL_TOKEN","ghcr.io/sooperset/mcp-atlassian:latest"]`.
On Windows, use the absolute `uvx.exe` path as the first array element.

### Any other MCP client (generic)
Almost every other client (Cursor `.cursor/mcp.json`, VS Code `.vscode/mcp.json`,
Windsurf, Cline, etc.) uses the same `mcpServers` JSON object — drop in the Gemini
block above. If a client uses TOML, use the Codex form. The server name (`jira`)
is arbitrary; pick what the tool surfaces nicely.

---

## Step 5 — Verify

**Verify connectivity first** (independent of any MCP client — isolates token/network
issues). Use the form that matches your deployment.

**Data Center (Bearer / PAT) — Windows:**
```powershell
$t=[Environment]::GetEnvironmentVariable('JIRA_PERSONAL_TOKEN','User')
try{$r=Invoke-RestMethod '<JIRA_URL>/rest/api/2/myself' -Headers @{Authorization="Bearer $t"} -ErrorAction Stop;"Jira OK: $($r.displayName)"}catch{"Jira FAILED: $($_.Exception.Message)"}
$c=[Environment]::GetEnvironmentVariable('CONFLUENCE_PERSONAL_TOKEN','User')
try{$r=Invoke-RestMethod '<CONFLUENCE_URL>/rest/api/user/current' -Headers @{Authorization="Bearer $c"} -ErrorAction Stop;"Confluence OK: $($r.displayName)"}catch{"Confluence FAILED: $($_.Exception.Message)"}
```
**Data Center (Bearer / PAT) — Linux/macOS:**
```bash
curl -s -o /dev/null -w "Jira -> %{http_code}\n"       -H "Authorization: Bearer $JIRA_PERSONAL_TOKEN"       <JIRA_URL>/rest/api/2/myself
curl -s -o /dev/null -w "Confluence -> %{http_code}\n" -H "Authorization: Bearer $CONFLUENCE_PERSONAL_TOKEN" <CONFLUENCE_URL>/rest/api/user/current
```

**Cloud (Basic auth — email:API token) — Windows:**
```powershell
$t=[Environment]::GetEnvironmentVariable('JIRA_API_TOKEN','User')
$h=@{Authorization="Basic "+[Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("<email>:$t"))}
try{$r=Invoke-RestMethod '<JIRA_URL>/rest/api/3/myself' -Headers $h -ErrorAction Stop;"Jira OK: $($r.displayName)"}catch{"Jira FAILED: $($_.Exception.Message)"}
```
**Cloud (Basic auth — email:API token) — Linux/macOS:**
```bash
curl -s -o /dev/null -w "Jira -> %{http_code}\n" -u "<email>:$JIRA_API_TOKEN" <JIRA_URL>/rest/api/3/myself
curl -s -o /dev/null -w "Confluence -> %{http_code}\n" -u "<email>:$CONFLUENCE_API_TOKEN" <CONFLUENCE_URL>/wiki/rest/api/user/current
```
Expect HTTP 200 / a name. Then **restart the agent CLI** and confirm the tools
appear (e.g. Claude Code: `claude mcp list` shows `jira -> connected`, and
`mcp__jira__jira_*` / `mcp__jira__confluence_*` tools are available; other CLIs
surface the tools in their own MCP/tools list).

## Troubleshooting
- **Tools missing / not connected** → restart the agent CLI; env vars set after it
  launched aren't picked up. Also confirm the CLI is reading the config file you
  edited (project vs. user scope).
- **401 / 403** → bad/expired token, or the server didn't inherit the token env var.
  Re-run the Step 1 verify block; if a token is `(EMPTY)`, you set it in a different
  scope or haven't restarted. On **Cloud**, also confirm the **email** is correct and
  present in the config `env` (`*_USERNAME`) — a valid token with the wrong/missing
  email still 401s. Re-create token, re-set env var, restart, re-verify.
- **400 / "url required" / connects but no data** → the URL didn't reach the server.
  The URLs live in the config `env` block (Step 4), not the OS env — confirm they're
  present and literal (e.g. `claude mcp get jira`), not `${VAR}` placeholders.
- **`command not found` / server fails to start** → the CLI couldn't find `uvx`
  (or `docker`). On Windows use the **absolute** uvx path in the config; on Linux/macOS
  ensure `~/.local/bin` is on the CLI's `PATH` (a GUI/IDE-launched CLI may have a
  minimal PATH — the absolute path is the safe fix everywhere).
- **Codex: `${VAR}` shows up literally / value blank** → Codex TOML does not expand
  `${VAR}` in the `env` table. Never put `${VAR}` in any config — non-secrets go in as
  **literal** strings, and the secret tokens ride in via OS-env inheritance.
- **`Invalid configuration: Invalid input` (Claude on Windows)** → you used
  `add-json` with inline JSON; PowerShell strips the embedded `"`. Use the
  `claude mcp add … -- <command> [args]` form above.
- **Docker: cannot connect to daemon** → start Docker Desktop / `dockerd`; confirm
  `docker version` works for your user.
- **Docker: 401 despite env set** → the host vars weren't forwarded. Each token needs
  a bare `-e NAME` flag in the docker args (no `=value`); a missing flag = missing
  var inside the container.
- **First run slow** → uvx downloads the package / docker pulls the image once, then
  caches.
- **Cloud vs Data Center** → Cloud uses `*_USERNAME` (email) + `*_API_TOKEN` (Basic
  auth); Data Center/Server uses `*_PERSONAL_TOKEN` (Bearer/PAT). Using the wrong pair
  for the deployment is the most common setup error.
- **Scope / lock down** → optional non-secret settings (add to the config `env`
  block next to the URLs, or as literal `-e NAME=value` docker flags):
  `JIRA_PROJECTS_FILTER`, `CONFLUENCE_SPACES_FILTER`, `READ_ONLY_MODE=true`.
