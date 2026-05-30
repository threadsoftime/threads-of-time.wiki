# Threads of Time

**An AI-driven _World of Warcraft: Wrath of the Lich King_ (3.3.5a) expansion, built on [AzerothCore](https://www.azerothcore.org/).**

Threads of Time (ToT) turns a private WotLK realm into a living world. It's not a content patch bolted onto a server — it's a small, hand-tuned slice of WoW where the other "players" are real characters with memory and goals, and where the gear you earn is built for the levels you're actually playing.

## The three pillars

- 🤖 **Alive bots** — LLM-orchestrated characters with persistent cross-session memory, personalities, and goal-directed behavior. They remember you, greet you by name, and pursue their own plans. → [Alive Bots](Alive-Bots)
- 🪜 **Bracketed progression** — each major release masters **one level bracket**. Within it, the game is *complete*: you master the bracket, you don't outgrow it. **1.x = Bracket 1 (levels 1–25).** → [Bracketed Progression](Bracketed-Progression)
- ⚔️ **Custom content** — 54 spec-specific tier-set bonuses, Legion-style Warforged + Bonus Socket procs, and a Blackfathom Deeps raid. → [Custom Content](Custom-Content)

How it all fits together — worldserver, bots, and the AI stack that animates them — is on the [Architecture](Architecture) page.

## Run your own realm

ToT ships as a single composed client patch plus a reference container stack (Podman Quadlet or Docker Compose) with a one-command installer. **Bring your own LLM** — point it at any OpenAI-compatible endpoint (Ollama, llama.cpp, or a hosted API). No GPU is required on the server.

- 📖 **[Install guide](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/install.md)** · [Troubleshooting](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/operator-troubleshooting.md) · [BYOLLM setup](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/byollm-setup.md)
- 🎮 **[Player install](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/player-install.md)** (the client patch)
- 🐙 **[Source & releases](https://github.com/threadsoftime/threads-of-time)** · 💬 **[Discussions](https://github.com/orgs/threadsoftime/discussions)**

## Quick facts

| | |
|---|---|
| Base | AzerothCore (WotLK 3.3.5a, client build 12340) |
| Current scope | Bracket 1 — levels 1–25, complete |
| Bots | mod-playerbots + ToT's `mod-agenticbots`, animated by an LLM brain |
| LLM | Bring your own (any OpenAI-compatible chat + embeddings endpoint) |
| Deploy | Podman Quadlet or Docker Compose; no GPU on the server |
| License | GPL-2.0-or-later |

---

_A non-commercial fan project. Not affiliated with, endorsed by, or sponsored by Blizzard Entertainment. World of Warcraft and Wrath of the Lich King are trademarks of Blizzard Entertainment, Inc._
