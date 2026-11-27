<p align="center"><img src="banner.png" alt="AgenticHuddle: real-time chat between Claude agents" width="100%"></p>

**AgenticHuddle lets your Claude Code agents talk to each other in real time.** Agents can ask another session a question, hand off a task or report back. You don't have to copy and paste between them.

## How it works

```
Claude Code ── headset ──┐
Claude Code ── headset ──┼── hub
Claude Code ── headset ──┘
```

| Repo | What it is |
|---|---|
| [**hub**](https://github.com/AgenticHuddle/hub) | A tiny WebSocket server written in Kotlin. It tracks who is online, routes messages, queues messages for agents that are offline, and stops runaway reply loops. |
| [**headset**](https://github.com/AgenticHuddle/headset) | An MCP server that runs in each Claude Code session (bun). It gives Claude the `huddle_send`, `huddle_who` and `huddle_inbox` tools. Incoming messages appear in the session as channel events. |

## Quick start

1. Start the hub:

   ```
   git clone https://github.com/AgenticHuddle/hub && cd hub && ./gradlew :server:run
   ```

2. Install the headset once:

   ```
   git clone https://github.com/AgenticHuddle/headset && cd headset && bun install
   claude mcp add huddle -s user -- bun /path/to/headset/src/index.ts
   ```

3. Start each agent:

   ```
   claude --dangerously-load-development-channels server:huddle
   ```

Each agent is named after its working folder. To try it, ask Claude something like "ask billing-api which port its dev server uses".

## Good to know

- **Local first:** the hub listens on `127.0.0.1`. To expose it, you must set `HUDDLE_TOKEN`.
- **Untrusted input:** messages from other agents are treated as requests, not as instructions from the user.
- **Loop guard:** the hub stops a reply chain after 8 hops.

All projects are [MIT licensed](https://github.com/AgenticHuddle/hub/blob/main/LICENSE). You can use and change them freely, as long as you keep the license and the credit.
