# Architecture

Threads of Time is an AzerothCore server plus a small stack of services that give the bots a mind. This page explains the pieces and how a bot actually "thinks."

## The stack

```
                         ┌─────────────── the "mind" ───────────────┐
  Player ── WoW client ──►  worldserver (AzerothCore)
                              ├─ mod-playerbots   (bot bodies + skills)
                              └─ mod-agenticbots  (ToT bot-AI module)
                                        │  exposes a control + observation surface
                                        ▼
                              harness  (FastMCP daemon)  ── obs.* / bot.* / gm.* / memory.* tools
                                        ▲                              │
                                        │                              ▼
                              brain  (decision loop)  ◄──────────  memory  (per-bot, persistent)
                                        │
                                        ▼
                              your LLM endpoint (BYO, OpenAI-compatible)
```

**worldserver** — a forked AzerothCore. ToT edits AC's source directly and adds its modules. The game world, combat, quests, items, and the bots' *capabilities* all live here.

**mod-playerbots** — the upstream bot framework that gives bots bodies: they can move, fight, quest, use professions, and join groups. ToT does not fork or vendor it; operators install it alongside (the pre-built container image bakes it in). It's the bots' "muscle memory."

**mod-agenticbots** — ToT's own module. It calls mod-playerbots's public API and adds the hooks the AI layer needs to observe and direct specific bots.

**harness** — a small daemon that exposes the worldserver over a clean tool API (both an HTTP `/v1/*` surface and an MCP surface). Four tool families:
- `obs.*` — *observe*: a bot's state, position, inventory, group, quests, the bot population, nearby players.
- `bot.*` — *act*: set a goal, send chat, follow, join/leave a group, queue for a dungeon, set role/strategy, stop.
- `gm.*` — *admin*: teleport, set level, grant items, run console commands.
- `memory.*` — read/write/search a bot's memories.

**brain** — the decision loop. For each living bot it runs a tick: **perceive** (call `obs.*`) → **recall** (pull relevant memories) → **decide** (ask the LLM what to do next, given personality + goals + situation) → **act** (call a `bot.*` tool) → **reflect** (write what happened back to memory). It's the part that turns a scripted bot into a character making choices.

**memory** — each bot's own persistent store. Episode-shaped events and entity relationships, searchable by meaning (embeddings), time, and who-it's-about, with time-decay so old memories fade. This is what lets a bot remember you across a server restart.

## How a bot thinks (one tick)

1. **Perceive** — the brain reads the bot's situation through `obs.*`: where it is, who's around, its group, its health, what just changed.
2. **Recall** — it pulls memories relevant to right now (e.g. "what do I know about this player I just met?").
3. **Decide** — it sends the situation + the bot's personality + active goals to your LLM, which returns a single structured decision (one tool call, or "do nothing for a while").
4. **Act** — the brain executes that decision through a `bot.*` tool.
5. **Reflect** — notable outcomes are written back to memory for next time.

Decisions are event-driven and paced: a bot busy with something checks in often; a settled one waits longer.

## Subset gating — who's "alive"

Running an LLM loop for every bot on a populated realm would be wasteful, so ToT animates a **configurable subset**. Of the full bot population, a handful (operator-set, e.g. 10) are promoted to **living characters** driven by the brain; the rest run mod-playerbots's stock strategies. A gate continuously selects which bots are "alive" based on who's near players and what's happening, so the characters you actually interact with are the ones getting the full treatment.

## Bring your own LLM

The brain talks to **one OpenAI-compatible endpoint** for chat and one for embeddings — Ollama, llama.cpp, or a hosted API all work. The server host needs **no GPU**; the LLM runs wherever you point it. If the endpoint goes away, bots simply hold their last goal and the world keeps running. See **[BYOLLM setup](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/byollm-setup.md)**.

## How it's deployed

A single pod runs the database, the worldserver + authserver, and the three sidecars (harness, brain, memory), all `.env`-driven. A first-boot step creates the databases and applies the schema; after that it's `tot up`. Full details in the **[Install guide](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/install.md)**.
