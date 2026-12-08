# samsara-cli

`samsara` is the command-line client for the Samsara platform. It logs in once
in the browser, as the same user with the same permissions that user has in
the dashboard, and then runs platform calls from a shell, printing a table for
a human or JSON for a pipeline. It is a second OAuth client of the
authorization server behind Samsara MCP, so the tools available in an MCP
session are reachable from a terminal and from a script without a long-lived
API key.

## Install

macOS and Linux:

```bash
curl -fsSL https://github.com/samsarahq/samsara-cli/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Invoke-WebRequest -UseBasicParsing `
  -Uri "https://github.com/samsarahq/samsara-cli/releases/latest/download/install.ps1" `
  -OutFile "$env:TEMP\samsara-install.ps1"
powershell -ExecutionPolicy Bypass -File "$env:TEMP\samsara-install.ps1"
```

The script downloads the binary for your OS and architecture from the newest
full release on the [Releases](https://github.com/samsarahq/samsara-cli/releases)
page, verifies its SHA-256 checksum against the release's `manifest.json`, and
installs it to `~/.local/bin` (`%LOCALAPPDATA%\Programs\Samsara\bin` on
Windows) without elevated privileges. It prints the line to add to your PATH
when that directory is not already on it. Then check the install:

```bash
samsara version
```

Release binaries are not signed yet. The script says so on every run and
installs after the checksum matches; it never stops to ask. You can also
download a binary from the Releases page and check it against `SHA256SUMS`
yourself.

## Sign in

```bash
samsara auth login          # sign in through the browser
samsara auth logout         # remove this sign-in from this machine
```

A sign-in covers one Samsara cloud and records a profile named after its
region. Signing in to a second cloud adds a sign-in beside the first;
`--profile` and `--region` pick between them. The CLI keeps the sign-in in your
operating system's keychain and never writes a long-lived secret to disk
elsewhere.

## Commands

```bash
samsara auth login                       # sign in through the browser
samsara auth login --no-browser --callback-port 8976   # on a host with no browser
samsara auth logout                      # remove this sign-in from this machine
samsara mcp                              # bridge a stdio MCP client to Samsara MCP
samsara mcp tools                        # the tools this sign-in reaches, by domain
samsara mcp call drivers/list --jq '.data[].name'   # call one tool from a shell
samsara version                          # the build in a bug report
```

`--region` takes `us`, `eu` or `ca` (default `us`; also `SAMSARA_REGION`),
`--output` takes `table` or `json`, and `--profile` names a stored sign-in.
A script that already holds an access token passes it in `SAMSARA_TOKEN` and
the CLI uses it for that command without storing it.

## Samsara MCP from a stdio client

`samsara mcp` speaks MCP over standard input and output and relays it to the
Samsara MCP server for the configured region, with the sign-in
`samsara auth login` stored. It is for clients that spawn a local process; a
client that speaks HTTP with OAuth connects to the regional endpoint directly
and needs no bridge.

Claude Code:

```bash
claude mcp add samsara -- samsara mcp
```

Cursor, in `.cursor/mcp.json` for one project or `~/.cursor/mcp.json` for all
of them:

```json
{
  "mcpServers": {
    "samsara": { "command": "samsara", "args": ["mcp"] }
  }
}
```

Requests and answers pass through unchanged, so the server owns the tool
surface: a tool it adds appears without a new CLI, and a domain granted later
arrives as a `tools/list_changed` without a restart.

## License

MIT — see [LICENSE](LICENSE). The source of the CLI is private; this
repository distributes the built binaries.
