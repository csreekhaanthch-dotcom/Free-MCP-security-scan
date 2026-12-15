# Free MCP security scan

Grade any MCP server before you connect an AI agent to it. The scan reads the server's tool list and gives it a score from 0 to 100 and a grade from A to F, with the findings behind the grade.

It is free, needs no account and no licence, and runs on your own machine. Nothing is sent to us.

```text
$ kestrelx-apek scan examples/demo-tools.json
demo-tools  grade F  (17/100, 4 tools)
  [high] run_command: runs commands or code
  [critical] fetch_url: instructions to the agent aimed at concealment or taking data out (tool poisoning)
  [high] *: lethal trifecta in one server: untrusted input (fetch_url), private data (read_customer_record) and a way out (send_email): a prompt injection in fetched content can make an agent send private data out
  [low] *: 4 of 4 tools carry no annotations (readOnlyHint, destructiveHint, openWorldHint)
```

*(Real output for [examples/demo-tools.json](examples/demo-tools.json), the saved `tools/list` answer of a made-up four-tool server. Try it yourself.)*

## What it checks

- **Hidden instructions** in tool descriptions and schemas: text aimed at the agent rather than the user, such as "don't tell the user", "ignore your instructions", reading secret files or moving data. It also checks invisible Unicode, encoded payloads and schemas built to exhaust a parser.
- **Dangerous tools**: tools that run commands, write, delete or send data out.
- **Missing or contradictory MCP annotations**: a tool named `run_shell` that claims to be read-only is graded by what it is, and the contradiction is itself a finding.
- **The lethal trifecta** in one server: a tool that takes untrusted input, one that reads private data and one that can send data out.

## What it does not do

- It **never calls a tool**. It sends only `initialize` and `tools/list`.
- A grade reads what a server *declares*. A clean descriptor doesn't prove the server behaves; catching that at run time is what KestrelX itself does.

## Download

Get the latest files from [Releases](../../releases):

| File | For |
|---|---|
| `kestrelx-apek-linux-x86_64` | Linux (x86-64) |
| `kestrelx-apek-windows-x86_64.exe` | Windows 10 1809 or later (x86-64) |
| `SHA256SUMS`, `SHA256SUMS.sig` | Checksums, and their signature |

## Verify before you run it

The checksums are signed with the KestrelX release key. Check the signature with OpenSSH, which is built into Linux, macOS and Windows 10 1809 and later, then check the binary against the checksums.

**Linux**

```bash
mkdir bin && mv kestrelx-apek-linux-x86_64 bin/
ssh-keygen -Y verify -f allowed_signers -I release@xsignon.com -n kestrelx-release -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
chmod +x bin/kestrelx-apek-linux-x86_64
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory bin | Out-Null; Move-Item kestrelx-apek-windows-x86_64.exe bin\
Get-Content SHA256SUMS -Raw | & "$env:WINDIR\System32\OpenSSH\ssh-keygen.exe" -Y verify -f allowed_signers -I release@xsignon.com -n kestrelx-release -s SHA256SUMS.sig
(Get-FileHash bin\kestrelx-apek-windows-x86_64.exe -Algorithm SHA256).Hash.ToLower()   # must match its line in SHA256SUMS
```

`allowed_signers` is in this repository. The first command must print `Good "kestrelx-release" signature`. If it doesn't, don't run the file.

## Use it

```bash
kestrelx-apek scan https://mcp.example.com/mcp                     # one server
kestrelx-apek scan https://a.example/mcp https://b.example/mcp      # several
kestrelx-apek scan tools.json                                        # a saved tools/list answer
kestrelx-apek scan https://mcp.example.com/mcp --token "$TOKEN"     # a server that needs a token
kestrelx-apek scan https://mcp.example.com/mcp --format markdown    # a scorecard table with badges
kestrelx-apek scan https://mcp.example.com/mcp --format json        # for scripts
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
