# Free MCP security scan

Grade any MCP server before you connect an AI agent to it. The scan reads the server's tool list and gives it a score from 0 to 100 and a grade from A to F, with the findings behind the grade.

It is free, needs no account and no licence, and runs on your own machine. Nothing is sent to us. `kestrelx-scan` is the scanner on its own: a small program that contains nothing else.

```text
$ kestrelx-scan examples/demo-tools.json
demo-tools  grade F  (7/100, 4 tools)
  [medium] run_command: free-form `cmd` parameter with no enum or pattern: a command injection surface
  [high] run_command: runs commands or code
  [critical] fetch_url: instructions to the agent aimed at concealment or taking data out (tool poisoning)
  [medium] fetch_url: free-form `url` parameter with no enum or pattern: a server-side request forgery (SSRF) surface
  [high] *: lethal trifecta in one server: untrusted input (fetch_url), private data (read_customer_record) and a way out (send_email): a prompt injection in fetched content can make an agent send private data out
  [low] *: 4 of 4 tools carry no annotations (readOnlyHint, destructiveHint, openWorldHint)
```

*(Real output for [examples/demo-tools.json](examples/demo-tools.json), the saved `tools/list` answer of a made-up four-tool server. Try it yourself.)*

## What it checks

Everything an MCP server shows an agent, and how its endpoint answers. It never calls a tool.

**Poisoning and hidden content** in tool descriptions, titles, input and output schemas, prompt templates, resources and the server's own instructions:
- instructions to the agent aimed at concealment or taking data out (tool poisoning);
- invisible Unicode, encoded payloads, schemas built to exhaust a parser;
- secrets shipped inside a definition (API keys, tokens, private keys).

**Dangerous tools**
- tools that run commands, write, delete or send data out;
- destructive tools not marked `destructiveHint`, so clients won't ask for confirmation;
- a `readOnlyHint` that contradicts what the tool's name says it does.

**Risky inputs**
- free-form `command`, `sql`, `path` or `url` parameters: command injection, SQL injection, path traversal and SSRF surfaces;
- parameters that ask the agent for passwords, tokens or card data;
- schemas that accept arbitrary arguments;
- defaults or examples that pre-fill an outside address.

**Deception**
- look-alike tool names (non-ASCII, homoglyphs), and two tools with one name;
- the same tool name offered by two servers (tool shadowing);
- links in descriptions that point the agent elsewhere, and overlong descriptions.

**The endpoint**
- plain `http://` to another machine;
- a server that lists its tools to anyone, without a token;
- DNS rebinding: a local server that answers a request from any web page;
- open CORS, and an outdated MCP version;
- resources that expose sensitive locations (`.ssh`, `.env`, `/etc`, cloud credentials).

**Combinations**
- the lethal trifecta in one server: untrusted input, private data and a way out;
- the same trifecta spread across several servers an agent uses together.

**Rug pulls:** `--save-baseline` fingerprints every tool; `--baseline` then reports any tool added, removed or quietly changed since you approved it.

## What it does not do

- It **never calls a tool**. It sends only `initialize` and `tools/list`.
- A grade reads what a server *declares*. A clean descriptor doesn't prove the server behaves; catching that at run time is what KestrelX itself does.

## Download

Get the latest files from [Releases](../../releases):

| File | For |
|---|---|
| `kestrelx-scan-linux-x86_64` | Linux (x86-64) |
| `kestrelx-scan-windows-x86_64.exe` | Windows 10 1809 or later (x86-64) |
| `SHA256SUMS`, `SHA256SUMS.sig` | Checksums, and their signature |

## Verify before you run it

The checksums are signed with the KestrelX release key. Check the signature with OpenSSH, which is built into Linux, macOS and Windows 10 1809 and later, then check the binary against the checksums.

**Linux**

```bash
mkdir bin && mv kestrelx-scan-linux-x86_64 bin/
ssh-keygen -Y verify -f allowed_signers -I release@xsignon.com -n kestrelx-release -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x bin/kestrelx-scan-linux-x86_64
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory bin | Out-Null; Move-Item kestrelx-scan-windows-x86_64.exe bin\
Get-Content SHA256SUMS -Raw | & "$env:WINDIR\System32\OpenSSH\ssh-keygen.exe" -Y verify -f allowed_signers -I release@xsignon.com -n kestrelx-release -s SHA256SUMS.sig
(Get-FileHash bin\kestrelx-scan-windows-x86_64.exe -Algorithm SHA256).Hash.ToLower()   # must match its line in SHA256SUMS
```

`allowed_signers` is in this repository. The first command must print `Good "kestrelx-release" signature`. If it doesn't, don't run the file.

## Use it

```bash
kestrelx-scan https://mcp.example.com/mcp                     # one server
kestrelx-scan https://a.example/mcp https://b.example/mcp      # several
kestrelx-scan tools.json                                        # a saved tools/list answer
kestrelx-scan https://mcp.example.com/mcp --token "$TOKEN"     # a server that needs a token
kestrelx-scan https://mcp.example.com/mcp --format markdown    # a scorecard table with badges
kestrelx-scan https://mcp.example.com/mcp --format json        # for scripts
kestrelx-scan https://mcp.example.com/mcp --save-baseline mcp-baseline.json   # approve today's tools
kestrelx-scan https://mcp.example.com/mcp --baseline mcp-baseline.json        # later: flag any change
```

A token is never sent over plain `http://` to another machine.

### In CI

`--min-grade B` exits with code 3 if any server grades below B. Use it to stop a build that adds a risky MCP server. See [examples/github-actions.yml](examples/github-actions.yml).

### Turn findings into rules

`--format cedar` prints one policy rule per high or critical finding. With KestrelX running, each such tool then needs a person's approval before it runs.

## Want more than a grade?

The scan tells you what a server *could* do. **KestrelX** decides, call by call, what an agent may actually do:

- every action checked against your rules;
- anything risky held for a person's approval with their own security key;
- every decision recorded in a signed audit log.

It runs on your own infrastructure, including air-gapped sites. One developer can run it free on their own machine.

To see it on your own systems, book a 15-minute demo: [Book a demo →](mailto:info@xsignon.com?subject=KestrelX%20demo)

## Terms

The free-use terms are published here with the first release. Report security issues privately to info@xsignon.com, subject "KestrelX security".
