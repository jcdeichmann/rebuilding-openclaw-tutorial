# Rebuilding OpenClaw from Scratch

Source code for the **Rebuilding OpenClaw from Scratch** YouTube series.

Each part builds on the last. Start with Part 1 and work forward.

---

## The Series

| Part | Topic | Status |
|------|-------|--------|
| [Part 1](./part-1) | The Agent Loop | ✅ Available |
| [Part 2](./part-2) | Soul — Personality & Memory | Coming soon |
| [Part 3](./part-3) | Telegram Integration | Coming soon |
| [Part 4](./part-4) | Heartbeat + Cron | Coming soon |

---

## Part 1 — The Agent Loop

A minimal CLI agent. Type a message, the agent calls an LLM, runs tools if needed, and loops until it has a response.

### What's built

- `agent/loop.py` — the core agent loop
- `tools/filesystem.py` — read and write files
- `tools/exec.py` — run shell commands
- `session/manager.py` — persists conversation history to `~/.ai-assistant/sessions/`
- `main.py` — interactive CLI and single-shot mode

### Requirements

- Python 3.13+
- An [OpenRouter](https://openrouter.ai) API key

### Setup

```bash
cd part-1
pip install -r requirements.txt
export OPENROUTER_API_KEY=your_key_here
```

### Run

**Interactive mode:**
```bash
python3 main.py
```

**Single-shot mode:**
```bash
python3 main.py "what files are in the current directory"
python3 main.py "write hello world to /tmp/test.txt then read it back"
```

### How it works

1. Your message is sent to the LLM (Claude via OpenRouter)
2. If the LLM wants to call a tool, the agent executes it and feeds the result back
3. This loops until the LLM returns a plain text response
4. The full conversation is saved to `~/.ai-assistant/sessions/cli:default.jsonl`

---

## What is OpenClaw?

[OpenClaw](https://github.com/openclaw) is a self-hosted, always-on personal AI assistant with tools, memory, Telegram integration, and proactive heartbeat behavior. This series rebuilds it from scratch so you can understand exactly how it works.
