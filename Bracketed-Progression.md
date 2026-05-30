# Bracketed Progression

Most WoW content is a treadmill: you level through zones once, outgrow the gear in a week, and move on. Threads of Time inverts that. Each major release picks **one level bracket** and makes it *complete* — a self-contained game you master rather than rush past.

## The idea

> Within a bracket, gameplay is finished. You don't level out of the content; you get better at it.

A bracket is a band of levels with its own zones, dungeons, earnable gear, and tuning. Everything inside it is built to be played at that level — the tier sets, the raid, the drops, the bot behavior. There's no "real game starts at max level," because the bracket *is* the game.

## Bracket 1 — levels 1–25 (ToT 1.x)

The current release covers **Bracket 1: levels 1–25**. Inside it you get:

- A full leveling experience tuned for the band
- **54 spec-specific tier-set bonuses** that are *bracket-locked* — they work while you're inside the bracket's level window
- A **Blackfathom Deeps raid** retuned as a Bracket-1 raid
- **Warforged + Bonus Socket** procs on drops
- Living bots leveling and playing alongside you

See **[Custom Content](Custom-Content)** for the details of what drops and how the tier sets behave.

## Versioning follows the brackets

ToT uses `MAJOR.MINOR.PATCH`, anchored to brackets:

| Bump | Meaning |
|---|---|
| **MAJOR** | A new bracket. `1.x.x` = Bracket 1, `2.x.x` = Bracket 2, … |
| **MINOR** | Additive features within the current bracket (new content, new bot behavior). |
| **PATCH** | Fixes, balance tweaks, upstream AzerothCore catch-ups. |

Because a major version equals a bracket, you always know what a release is about: the first number tells you which slice of the game it masters.

## Client compatibility

Within a major version, minor and patch upgrades are **client-compatible** — the client patch is additive, so you don't re-download it for every update. Crossing into a new bracket (a new major) ships a new client patch. The server tells the client what it expects and warns or blocks mismatched clients with a clear message.

## What's not in 1.0.0

Brackets 2–7 are future majors — one bracket per major release, by design. 1.x stays focused on making Bracket 1 excellent rather than racing toward the level cap.
