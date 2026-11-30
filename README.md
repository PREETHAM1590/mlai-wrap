# mlai-wrap

Use your ML AI Code subscription from Claude Code, Codex, or any app that speaks the OpenAI or
Anthropic API.

mlai-wrap is one small Go program with two jobs:

1. **A local API server (the bridge).** It listens on `http://127.0.0.1:8197` and answers
   `/v1/chat/completions`, `/v1/messages` and `/v1/responses`. Behind those endpoints it uses the
   `mlai` CLI you are already signed in to, so requests are billed to your ML AI Code plan.
2. **A launcher.** `mlai-wrap claude` and `mlai-wrap codex` start Claude Code or Codex already
   pointed at the bridge, with the right address, key and model.

The program answers to two names: `mlai-wrap` and `mlai-bridge` are the same binary.

## Install

You need Node.js 18 or later for both packages.

### 1. Install the ML AI Code CLI (`mlai`) and sign in

mlai-wrap does its work through `mlai`, so install that first:

```bash
npm install -g mlai-code
mlai --version
```

Then sign in once with your ML AI Code account. This opens a browser:

```bash
mlai login
```

The sign-in is saved under `~/.mlai` and the bridge reuses it, so you don't have to sign in again
for mlai-wrap. No browser on that machine? See
[headless sign-in](docs/DEPLOYMENT.md#headless-sign-in).

### 2. Install mlai-wrap

```bash
npm install -g mlai-wrap
```

npm installs a prebuilt binary for your platform (Windows x64, Linux x64/arm64, macOS
x64/arm64). Nothing is compiled or downloaded at install time. The binary ships as an optional
dependency, so don't install with `--omit=optional` or `--no-optional`.

To use the launcher, Claude Code (`claude`) or Codex (`codex`) must be installed too. The bridge
on its own needs neither.

### 3. Check the setup

`doctor` checks that `mlai` is installed and signed in, and whether `claude` and `codex` are
installed:

```bash
mlai-wrap doctor
```

<details>
<summary>Build from source instead</summary>

Needs Go 1.26 or later.

```bash
git clone https://github.com/PREETHAM1590/mlai-wrap
cd mlai-wrap
go build -o mlai-wrap .        # on Windows: go build -o mlai-wrap.exe .
```

</details>

## Start

Open one terminal for the bridge and leave it running:

```bash
mlai-wrap serve -prewarm
```

Then start a client from any other terminal:

```bash
mlai-wrap claude                  # Claude Code with the default model (pixis-opus)
mlai-wrap codex -m pixis          # Codex with Pixis
```

Everything after the launcher options is passed to the client, for example
`mlai-wrap claude -m pixis -- --continue`.

If no bridge is running, `claude` and `codex` start a private one that lives as long as the
client. Running `serve` yourself is still better: every session then shares one bridge and one
warm connection.

To see whether the bridge is healthy and where requests spend their time:

```bash
mlai-wrap status
```

## Models

Models included in the Infinite plan, with no meter:

| Id | Name | Notes | Measured (direct mode) |
| --- | --- | --- | --- |
| `pixis-opus` | Opus 5.5R (default) | Strongest for hard coding work; supports `reasoning_effort` low/medium/high/max | TTFT 0.7–7.8 s · 60–135 tok/s |
| `pixis` | Pixis | Fast, tuned for coding tasks | TTFT 1.3 s · ~150 tok/s |
| `pixis-sol` | GPT 6.1R Sol | Very fast, very large context | TTFT 5.5 s · ~70 tok/s |
| `ml-ai-forge` | ML.ai Forge | ML.ai's own model, text only (no images) | TTFT 0.8 s · ~170 tok/s |

TTFT is the time to the first streamed token. The numbers come from one streamed request per
model through the bridge; your network and the time of day will change them. Method:
[docs/BENCHMARKS.md](docs/BENCHMARKS.md).

How to pick a model:

```bash
# one session
mlai-wrap claude -m pixis-opus
mlai-wrap claude -m pixis
mlai-wrap codex  -m pixis-sol
mlai-wrap codex  -m ml-ai-forge

# the bridge's default, used when a request names no model
mlai-wrap serve -model pixis           # or: MLAI_MODEL=pixis mlai-wrap serve
```

From any OpenAI or Anthropic SDK, send the id as `model`. With curl (bash):

```bash
curl http://127.0.0.1:8197/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"pixis","messages":[{"role":"user","content":"hello"}]}'
```

The same in Windows PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:8197/v1/chat/completions -Method Post -ContentType 'application/json' -Body '{"model":"pixis","messages":[{"role":"user","content":"hello"}]}'
```

`mlai-wrap models` lists every id the bridge accepts. Models that spend plan credits (GPT 6
Astra, Grok 4.7, ML.ai Coder, GLM 5.3, Claude Sonnet 5.5, Claude Fable 5.2) are in
[docs/MODELS.md](docs/MODELS.md).

## How it works

```
                         ┌──────────────── direct mode (default) ─────────────────┐
Claude Code ─┐           │                                                        ▼
Codex ───────┼──► bridge 127.0.0.1:8197 ── run token from the keeper ──► code.ml.ai gateway
your app ────┘           │                                                        ▲
                         └── fallback: mlai -p --output-format stream-json ───────┘
```

**One request, start to finish.**

1. A client sends an OpenAI or Anthropic request to the bridge.
2. The bridge checks the key (if one is set), looks in its short-lived cache, and waits for a
   free slot.
3. In **direct mode** it converts the request to the gateway's chat-completions format, sends
   it to the ML AI Code gateway, and streams the answer back token by token, converted into the
   format the client used (OpenAI Chat, Anthropic Messages or OpenAI Responses). Tools and tool
   calls go to the gateway natively, not through the prompt.
4. If direct mode can't be used, the bridge **falls back to the CLI**: it runs
   `mlai -p --mode ask` with the conversation on stdin and turns the result into the same
   response format. This path is slower (the CLI returns the whole answer at once), has a
   30,000-character limit, and imitates tool calls through the prompt.

**Why a keeper is needed.** The gateway only accepts a short-lived run token that the `mlai` CLI
creates when it starts a run. So the bridge keeps one `mlai` run alive in the background (the
keeper), reads that run's token from `~/.mlai/sessions/…`, and uses it for direct requests. With
mlai 0.3.27 a run lasts about 40 seconds, so the keeper starts a new run roughly once a minute
while you're working. Each of these is one run on your plan. `-prewarm` starts the first one
with the bridge, so your first request doesn't wait for it.

The keeper runs in its own folder outside any git repository. Inside a repository, `mlai`
records only the repository root, so the bridge could mistake another `mlai` run for its own.
If no such folder can be created, direct mode stays off and the CLI answers.

**How the launcher finds the bridge.** `serve` writes `~/mlai-bridge/serve.json` (readable only
by you) with its address and a random secret. Before the launcher sends a key or a prompt, it
challenges the bridge and checks the answer against that secret. A stale file or another program
on the port can't answer, and the launcher then starts a private bridge instead.

**Skill isolation.** `mlai` normally loads your Claude Code skills and agents into every run,
and on Windows some characters in them crash its engine. The bridge runs `mlai` with a separate
home folder that shares your sign-in and sessions but not your skills.

The full story, including timings and diagnostics, is in
[docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md).

## Commands

| Command | What it does |
| --- | --- |
| `serve [flags]` | Run the bridge. `mlai-bridge` with no command does the same. |
| `claude [-m ID] [--url URL] [--dry-run] [-- args]` | Start Claude Code against a bridge. |
| `codex [-m ID] [--url URL] [--dry-run] [-- args]` | Start Codex against a bridge. |
| `env <claude\|codex> [--url URL] [--powershell] [-m ID]` | Print the environment variables that point a client at a running bridge. |
| `models [--url URL]` | List the model ids of a running bridge. |
| `status [--url URL]` | Show build, keeper state, last fallback reason and recent request timings. Exits 1 if the bridge is down. |
| `doctor` | Check that `mlai`, `claude` and `codex` are installed and that `mlai` is signed in. |
| `version` | Print the version, Git commit, Go version and platform. |
| `help` | Print usage. `mlai-wrap` with no command does the same. |

Every option, variable and exit code: [docs/COMMANDS.md](docs/COMMANDS.md).

## Configuration

The settings you're most likely to change. Each flag has a matching environment variable.

| Flag | Variable | Default | What it does |
| --- | --- | --- | --- |
| `-port` | `MLAI_PORT` | `8197` | Port to listen on. |
| `-model` | `MLAI_MODEL` | `pixis-opus` | Model used when a request doesn't name one. |
| `-effort` | `MLAI_EFFORT` | empty | Default reasoning effort: `low`, `medium`, `high` or `max`. |
| `-prewarm` | `MLAI_PREWARM` | `false` | Start the keeper together with the bridge. |
| `-direct` | `MLAI_DIRECT` | `true` | Use the gateway directly; `false` always uses the CLI. |
| `-direct-only` | `MLAI_DIRECT_ONLY` | `false` | Answer `503` with the reason instead of falling back to the CLI. One request can ask for this with the header `X-MLAI-Direct-Only: true`. |
| `-api-key` | `MLAI_API_KEY` | empty | Require this bearer key on `/v1/*`. Prefer the variable, so the key doesn't show up in process lists. |
| `-bind` | `MLAI_BIND` | `127.0.0.1` | Listen address. Anything other than loopback also needs a key and `-allow-plain-http`. |

All of them: [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

## Security defaults

- The bridge listens on `127.0.0.1` only. It refuses to listen on any other address unless you
  set an API key **and** confirm with `-allow-plain-http` that plain HTTP is acceptable on your
  network. For remote use, put it behind a TLS reverse proxy: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).
- A private bridge started by the launcher gets a random key that only its client knows.
- `status` reports timings and paths only, never tokens or prompts. When the keeper fails, the
  error includes the end of its output with token-like strings masked.

## Known limits

- The keeper starts a new `mlai` run about once a minute while you work. Each run counts
  against your plan.
- The CLI fallback takes at most 30,000 characters, which agent requests from Claude Code and
  Codex usually exceed, so those clients rely on direct mode.
- `max_tokens` is only enforced in direct mode; the CLI has no output cap. If the limit matters,
  use `-direct-only` or the `X-MLAI-Direct-Only: true` header.
- A very small `max_tokens` can return an empty reply, because reasoning uses the tokens first.
- Server-side tools such as web search aren't available.
- Claude Code and Codex warn that they don't recognise the model ids. They carry on normally.

Fixes for the common problems: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Development

```bash
gofmt -l .        # must print nothing
go vet ./...
go test ./...
```

The tests use a stub `mlai`, so they need no account or network. The manual end-to-end check
and the release steps are in [docs/TESTING.md](docs/TESTING.md); rules for contributors are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## Documentation

| Page | Contents |
| --- | --- |
| [COMMANDS.md](docs/COMMANDS.md) | Every command, option, environment variable and exit code |
| [CONFIGURATION.md](docs/CONFIGURATION.md) | All flags and variables, skill isolation, API key |
| [HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md) | Direct mode, the keeper, the CLI path, tool calls, token accounting |
| [API.md](docs/API.md) | Endpoints, client setup, error codes, curl examples |
| [MODELS.md](docs/MODELS.md) | Every model id, plan, alias |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | Remote access, systemd, Docker, headless sign-in |
| [TESTING.md](docs/TESTING.md) | Automated tests, manual check, releasing |
| [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Known problems, their cause and the fix |
| [BENCHMARKS.md](docs/BENCHMARKS.md) | How the speed numbers were measured |

## License

MIT. See [LICENSE](LICENSE).
