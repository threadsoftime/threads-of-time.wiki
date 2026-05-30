# Alive Bots

The headline feature of Threads of Time is that the other characters on your realm aren't scripted filler. A subset of them are **living characters** — they have personalities, they remember, and they decide what to do with their own time. This page is about what that feels like and what's underneath it. For the plumbing, see [Architecture](Architecture).

## What "alive" means

A living bot is more than a combat routine. It:

- **Remembers you** across sessions — your name, that you grouped up last week, that you helped it with a quest. Restart the server and the memory is still there.
- **Has a personality** — a set of traits (how talkative, how brave, how greedy, how it feels about its "master," how it handles party invites) that shape its choices and its chat.
- **Pursues goals** — it sets and works toward objectives ("reach level 25", "run BFD with a group", "earn some gold"), and those goals persist and steer its behavior across many decisions.
- **Acts on its own time** — when nothing is happening, it doesn't stand still; it decides what *it* wants to do next.

The intended feel is a regular you keep running into — a player you recognize, who recognizes you back.

## Personality

Each living character carries a personality "card": traits on simple scales (talkativeness, courage, greed, attitude toward the player, party-invite policy, end-game appetites like PvP vs. raiding vs. gold). The brain feeds this card to the LLM with every decision, so the same situation produces different choices for different characters — and the same character stays recognizably itself over time.

## Memory

Every living bot has its own memory store. Two shapes of memory work together:

- **Episodes** — things that happened ("grouped with PlayerOne in BFD and we wiped on the second boss").
- **Entities** — who and what the bot knows, and how it relates to them.

Recall is hybrid: by **meaning** (semantic search over embeddings), by **time** (recent things weigh more), and by **who it's about** (entity-aware). Memories **decay** over time so the bot surfaces what's relevant now instead of dredging up everything. When a player whispers a bot, the brain can recall "what do I remember about this person?" before deciding how to respond.

## Goals

Goals are how a bot has continuity of intent. They can be created by the bot itself ("I have no goal — let me pick one that fits my personality") or extracted from conversation ("let's grind to 15 tonight" becomes a structured goal). They persist across ticks and sessions, and the brain references them in future decisions, so a living bot behaves like it's *working toward something* rather than reacting moment to moment.

## How many are alive

Not every bot on the realm runs a full LLM loop — that would be wasteful. ToT animates a **configurable subset** (the operator sets the count). A continuous gate promotes the bots near players and in interesting situations to "living," so the characters you actually meet are the fully alive ones, while the rest of the population runs solid stock behavior in the background. See [Architecture → Subset gating](Architecture#subset-gating--whos-alive).

## Bring your own LLM

The "thinking" runs on whatever OpenAI-compatible LLM you point ToT at — local (Ollama, llama.cpp) or hosted. Smarter models make for sharper characters; the system is designed to work with modest local models too. If the LLM is unreachable, living bots gracefully fall back to holding their last goal, and the world keeps running. → **[BYOLLM setup](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/byollm-setup.md)**
