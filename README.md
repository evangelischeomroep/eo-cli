<img src="./.github/banner.svg" alt="eo-cli" width="100%">

<p align="center">Use Azure PIM and EOchat from your terminal with the EO developer CLI.</p>

<p align="center">
  <a href="https://github.com/evangelischeomroep/eo-cli/releases/latest">Latest release</a> ·
  <a href="https://chat.eo.nl">EOchat</a>
</p>

`eo` is a small command-line tool for developers at the Evangelische Omroep. It wraps the Azure and EOchat chores of a working day, such as activating your Contributor role, approving a teammate's PIM request or asking EOchat about a diff, in one command each.

## What it does

- **Azure PIM in one command.** Activate your Contributor role for eight hours, see how long it has left, and approve your teammates' requests.
- **EOchat in the terminal.** Ask EOchat a question, pipe in a diff or a log as context, or chat interactively with its models and knowledge bases.
- **EOchat for Claude Code.** `eo mcp` exposes EOchat as an MCP server, so Claude Code or any MCP client can ask it questions.

## Installation

### Homebrew (macOS and Linux, recommended)

Use Homebrew 7.0.11 or later. Sign in to GitHub with an account that can read the EO repository.

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git --hostname github.com
brew tap evangelischeomroep/eo-cli https://github.com/evangelischeomroep/eo-cli
brew trust --cask evangelischeomroep/eo-cli/eo
brew install --cask evangelischeomroep/eo-cli/eo
```

For an existing installation, sign in the same way and run `brew upgrade --cask eo`.
Homebrew can also use a fine-grained `HOMEBREW_GITHUB_API_TOKEN` with read access to this repository's contents.

Homebrew also installs the Azure CLI dependency and shell completions. Sign in before using `eo`:

```bash
az login
```

### macOS (manual)

Download the correct binary from the [Releases page](https://github.com/evangelischeomroep/eo-cli/releases/latest):

| Mac | File |
|-----|------|
| Apple Silicon (M1/M2/M3) | `eo_darwin_arm64.tar.gz` |
| Intel | `eo_darwin_amd64.tar.gz` |

```bash
# Replace the URL with the correct architecture for your machine
gh release download --repo evangelischeomroep/eo-cli --pattern eo_darwin_arm64.tar.gz
tar -xzf eo_darwin_arm64.tar.gz
sudo mv eo /usr/local/bin/
```

Verify the installation:

```bash
eo version
```

### Via Go (developers)

If you have Go installed:

```bash
GOPRIVATE=github.com/evangelischeomroep/eo-cli go install github.com/evangelischeomroep/eo-cli/cmd/eo@latest
```

## Requirements

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed and logged in (`az login`)
- Access to at least one Azure subscription with PIM, such as _EO Studio Digitaal_
- For `pim approve`: you must be an approver on the relevant PIM policy
- For `ask` / `mcp`: an EOchat account on [chat.eo.nl](https://chat.eo.nl) and a personal API key (see below)

## Usage

```
eo <command> [flags] [arguments]
```

### Choosing a subscription

The `pim` commands work on any subscription your Azure account can reach. With one subscription, `eo` uses it; with several, it asks which one. Pass `--subscription` (`-s`) with a name or ID to skip the question, for example in scripts:

```bash
eo pim activate -s "EO Studio Digitaal" "deploying release 2.4"
eo pim status --subscription ai-team
```

`eo` uses the list the Azure CLI stored at `az login`; after you get access to a new subscription, run `az login` again.

### `eo pim activate`

Activate the Contributor role for 8 hours.

```bash
eo pim activate
eo pim activate "deploying release 2.4"
```

### `eo pim status`

Check whether your Contributor role is currently active and how long it has left.

```bash
eo pim status
```

### `eo pim approve`

List pending PIM requests and approve them.

```bash
# Interactive — pick which requests to approve
eo pim approve

# Approve everything at once
eo pim approve --all

# With a custom justification
eo pim approve --all "sprint review batch"
```

### `eo whoami`

Show the current Azure user (name, email) and active subscription.

```bash
eo whoami
```

### `eo ask`

Ask [EOchat](https://chat.eo.nl) (Open WebUI, with EO's custom models and knowledge bases) from the terminal. Answers stream in as they are generated.

**First time:** create a personal API key in EOchat under _Settings → Account → API keys_, then:

```bash
eo ask login
```

The key is checked, stored in `~/.config/eo/eochat.json` (mode 0600), and you pick a default model. Alternatively set `EOCHAT_API_KEY` in your environment.

```bash
# One question
eo ask "wat is het verschil tussen een Function App en een Container App?"

# Interactive chat (Claude Code style): type, get streamed answers, /help for commands
eo ask

# Pipe anything in as context
git diff | eo ask "review this change, focus on bugs"
make build 2>&1 | eo ask "what went wrong?"
cat error.log | eo ask

# Continue the previous conversation
eo ask -c "and how do I test that?"

# Pick a model for this question (ID, name, or a unique part of it)
eo ask -m gpt "..."

# Ground the answer in an EOchat knowledge base, or in a file you upload
eo ask -k "EO Handboek" "hoe vraag ik PIM aan?"
eo ask -f ./architectuur.pdf "summarize the trade-offs"

# System prompt, web search, plain output for scripts
eo ask -s "answer in Dutch, be brief" "..."
eo ask --web "..."
eo ask --raw "..." > answer.md
```

Housekeeping:

```bash
eo ask status          # server, user, default model, last conversation
eo ask models          # list the models you can use
eo ask model           # choose a default model (or: eo ask model <name>)
eo ask knowledge       # list knowledge bases usable with -k
eo ask logout          # remove the stored key
```

In the interactive chat: `/model [name]`, `/models`, `/knowledge`, `/use <kb>`, `/file <path>`, `/system <text>`, `/web`, `/new`, `/quit`. End a line with `\` to continue on the next line. Ctrl+C stops the current answer; Ctrl+D quits.

Conversations are kept locally (for `-c`), not in the EOchat web history.

### `eo mcp`

Let Claude Code (or any MCP client) use EOchat as a tool. `eo mcp` runs a [Model Context Protocol](https://modelcontextprotocol.io) server on stdin/stdout that exposes `eochat_ask`, `eochat_list_models` and `eochat_list_knowledge`, using the same login as `eo ask`.

```bash
eo ask login          # once, if you have not already
eo mcp install        # runs: claude mcp add --scope user eochat -- eo mcp
```

Use `eo mcp install --project` to register it in the current repository's `.mcp.json` instead. Manual configuration for other clients:

```json
{ "mcpServers": { "eochat": { "command": "eo", "args": ["mcp"] } } }
```

Then, inside Claude Code: _"Use eochat_ask to check how EO names Azure resources"_ or _"Ask EOchat's EO Handboek knowledge base how PIM approvals work"_.

### `eo completion`

Output a shell completion script so Tab completes commands and flags.

**zsh** — add to `~/.zshrc`:

```zsh
source <(eo completion zsh)
```

**bash** — load [bash-completion](https://github.com/scop/bash-completion), then add to `~/.bashrc`:

```bash
source <(eo completion bash)
```

**fish** — save to Fish's completions directory:

```fish
mkdir -p ~/.config/fish/completions
eo completion fish > ~/.config/fish/completions/eo.fish
```

After reloading your shell, Tab completion works:

```
eo p<Tab>        → eo pim
eo pim <Tab>     → eo pim activate / eo pim approve / eo pim status
eo ask <Tab>     → eo ask login / models / model / ...
eo ask -f <Tab>  → local files
```

### `eo version`

Print the current version.

```bash
eo version
```

### Help

```bash
eo --help
eo help pim
eo pim approve --help
eo ask models --help
```

## Contributing

Working on this repo? [AGENTS.md](./AGENTS.md) has the setup, conventions and checks.
