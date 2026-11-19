<div align="center">

# 📊 session-stats

**A live stats bar for Claude Code, right above your prompt.**

Turns, speed, tokens, cache hits and context, at a glance, without leaving the chat.

![Claude Code](https://img.shields.io/badge/Claude%20Code-mod-FF9A1F)
![license](https://img.shields.io/badge/license-MIT-5FE3A1)

</div>

```
▶  ◉ live  22/97  ▰▰▰▱▱ │ ⧉ 98% ▰▰▰▰▰ │ ◔ 16% ▰▱▱▱▱ │ ↑14.4M ↓63.5k │ ⏱ 12m54s
```

---

## ✨ Features

- 🟢 **Live or standby**: see at a glance whether the model is working right now.
- ⚡ **Model-colored pulse**: a glow gauge of the current speed against the session's peak.
- 💾 **Cache hit gauge**: know when your prompt cache is paying off (and when it isn't).
- 🧠 **Context gauge**: watch the context window fill up before it surprises you.
- 📋 **Full report**: one click opens a three-column breakdown of the whole session.
- 🖱️ **Hover details**: point at any stat for a one-line explanation.
- 📐 **Fits any width**: on a narrow panel the gauges step aside, so nothing gets cut off.
- 🖥️ **Works in the app and the terminal**: the terminal look uses solid blocks and no background fills.

## 🔍 Reading the bar

| Piece | Meaning |
|---|---|
| `▶` / `▼` | Opens or closes the full session report |
| `◉ live` / `○ standby` | The model is working / idle. Live takes the model's color |
| `22/97` | Your turns / model requests (steps, subagents included) |
| `▰▰▰▱▱` | **Pulse**: latest tok/s against the session's peak |
| `⧉ 98%` | **Cache hit**: share of prompt tokens read from cache |
| `◔ 16%` | **Context used**: how full the context window is |
| `↑14.4M ↓63.5k` | Tokens in / out |
| `⏱ 12m54s` | Active time (LLM + tools) |

On standby the stats rest in gray. They light up only while the model is live, so color always means "something is happening".

### 🎨 Pulse colors by model

| Model | Color |
|---|---|
| Opus | 🟡 yellow |
| Fable | 🟠 orange |
| Haiku | 🟢 green |
| Sonnet | 🟣 magenta |

## 📋 The full report

Click `▶` to open three columns, each in its own tone:

| Column | Tone | Shows |
|---|---|---|
| **ACTIVITY** | model color | Pulse gauge, turns/steps, output tok/s, time to first token, LLM/tool time |
| **TOKENS** | sky blue | Shaded cache-hit gauge, in, out, cached, cache write / uncached |
| **CONTEXT** | mint | Context gauge and the largest parts (messages, tools, system prompt, ...) |

🔴 A column turns red when something needs attention: cache hit under 50%, or context at 80% or more.

The numbers stay a calm gray, so the report is easy on the eyes.

## 📦 Install

**From a shell:**

```bash
claude plugin install session-stats --marketplace Yad-Tazheh/claude-session-stats
```

**At the prompt of a terminal session:**

```
/plugin install session-stats --marketplace Yad-Tazheh/claude-session-stats
```

Answer `y` to add the marketplace, then press Enter for the user scope.

**In the desktop app**, where `/plugin` does not run:

1. Click **+** next to the prompt box, then **Plugins**.
2. **Add marketplace** with `Yad-Tazheh/claude-session-stats`.
3. **Add plugin**.

Restart Claude Code to load it.

## 🔄 Update

```bash
claude plugin marketplace update claude-session-stats
claude plugin update session-stats@claude-session-stats
```

Then restart.

## ⌨️ Command

| Command | Effect |
|---|---|
| `/statsbar` | Toggle the bar |
| `/statsbar show` | Show the bar |
| `/statsbar hide` | Hide the bar |

## 📝 Notes

- Counts start when the mod loads.
- Tool time leaves out the Agent tool: a subagent's time counts as its own LLM and tool time.
- Colors are fixed hex values, so the bar looks the same on every install and theme.
- Function hooks are an early-access Claude Code surface and may change between releases.

## 📄 License

[MIT](LICENSE)
