# Zugabot MCP Bridge

A tiny stdio MCP server that lets MCP clients (Claude Code, Cursor, etc.)
delegate tasks to a remote [Zugabot](https://zugabot.ai) A2A endpoint. The
client sees ordinary MCP tools; this process translates each tool call into
an A2A JSON-RPC `SendMessage` under the hood.

```
Claude Code ──stdio MCP──► zugabot_mcp_bridge.py ──HTTP(S) A2A─► zugabot.ai/a2a
   (your PC)                    (your PC)                         (remote)
```

## Who can use this: the operator only

There is one A2A key for a whole Zugabot, and no per-person accounts. The
server compares the token you send with its single `ZUGABOT_A2A_TOKEN`. That
key runs Zugabot's skills and also reads its notes (the `library_*` tools).

**Never share it.** Anyone who has it has the same access as you, the server
cannot tell you apart, and the only way to cut someone off is to change the key
everywhere it is used.

## What you need

1. The operator key: the value of the server's `ZUGABOT_A2A_TOKEN`
2. Zugabot's A2A URL — **not** `https://zugabot.ai`. Verified
   2026-07-19: that URL is the ZugaApp product frontend, not the Zugabot
   agent's A2A endpoint — it 200s with an HTML page, and the bridge (or
   this README's own smoke test) fails with a JSON error against it. The
   agent's `/a2a` + `/.well-known/agent.json` only exist wherever the
   operator's Zugabot daemon actually runs (e.g. a LAN IP:port) — use
   that, not the public product URL.

Keep the key out of git. Store in your OS keychain or a local `.env`.

## Install

```bash
git clone https://github.com/Zuga-luga/zugabot-mcp-bridge.git
cd zugabot-mcp-bridge

python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\activate

pip install -r requirements.txt
```

## Configure

Set two environment variables:

```bash
# Linux/macOS
export ZUGABOT_A2A_TOKEN="<operator-key>"
export ZUGABOT_A2A_URL="http://<zugabot-host>:<port>"  # see above

# Windows PowerShell
$env:ZUGABOT_A2A_TOKEN = "<operator-key>"
$env:ZUGABOT_A2A_URL   = "http://<zugabot-host>:<port>"
```

`ZUGABOT_A2A_URL` code-defaults to `https://zugabot.ai` if unset, but that
default does not currently resolve to a working A2A endpoint (see above) —
treat the env var as required, not optional, until the operator's Zugabot
is reachable at that public URL.

## Smoke test (before wiring into Claude Code)

```bash
python - <<'EOF'
import os, httpx
url = os.environ["ZUGABOT_A2A_URL"] + "/.well-known/agent.json"
print(httpx.get(url).json()["name"])   # expected output: Zugabot
EOF
```

If you see `Zugabot`, the endpoint is reachable. If you get a JSON decode
error, `ZUGABOT_A2A_URL` is pointed at something that isn't the A2A
endpoint (most likely `https://zugabot.ai` — that's the product frontend,
not this).

## Register with Claude Code

```bash
claude mcp add zugabot -- python /absolute/path/to/zugabot_mcp_bridge.py
```

On Windows use the full path including drive letter, e.g.
`C:\src\zugabot-mcp-bridge\zugabot_mcp_bridge.py`.

Verify:
```bash
claude mcp list | grep zugabot
```

## Tools the bridge exposes to Claude Code

| Tool                    | What it does                                                  |
|-------------------------|---------------------------------------------------------------|
| `delegate_to_zugabot`   | Run a Zugabot skill. Args: `skill`, `prompt`.                 |
| `list_zugabot_skills`   | Fetch Zugabot's Agent Card and list available skills.         |
| `library_ask`           | Search Zugabot's notes by meaning. Args: `question`, `k`.     |
| `library_grep`          | Regex search over every note. Args: `pattern`, `glob`.        |
| `library_find`          | List note paths. `glob`: `*` also crosses folders.            |

Example Claude Code prompts once wired:

```
> use list_zugabot_skills to see what zugabot can do
> use delegate_to_zugabot with skill="review_queue" and prompt="what's pending"
```

## Troubleshooting

| Symptom                                   | Fix                                                       |
|-------------------------------------------|-----------------------------------------------------------|
| `ERROR: set ZUGABOT_A2A_TOKEN`            | Env var missing in the shell you launched Claude from.    |
| `auth rejected — check ZUGABOT_A2A_TOKEN` | Not the same string as the server's `ZUGABOT_A2A_TOKEN`.  |
| `[task failed] unknown skill`             | Skill id doesn't exist: re-run `list_zugabot_skills`.     |
| `[task failed] ...`                       | The skill ran and failed; the text says why.              |
| `did not answer within 300s`              | It may still be running. Check before you send it again.  |
| `connection ... dropped`                  | It may already have run. Check before you send it again.  |

## Security notes

- The bridge has **no local secrets** other than the env var you set. Nothing
  is written to disk.
- Traffic uses whatever `ZUGABOT_A2A_URL` says. A plain `http://` address on your own network is NOT
  encrypted, and the token travels with every call: use `https://` anywhere else.
- One shared key, so the server's call log cannot say who made a call.
- Rotating the key = change `ZUGABOT_A2A_TOKEN` on the server, then in every
  place that uses it.

## Protocol references

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Anthropic's open protocol for agent↔tool communication
- [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/latest/specification/) — Linux Foundation open standard for agent↔agent delegation

## License

MIT © 2026 Antonio Delgado
