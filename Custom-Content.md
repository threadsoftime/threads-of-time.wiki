# Custom Content

Bracket 1 isn't stock AzerothCore with bots bolted on — it has its own gear systems, drops, and a raid, all tuned for levels 1–25.

## Spec-specific tier sets (54 bonuses)

ToT ships **54 tier-set bonuses**, one set tailored to each class/spec, earnable inside Bracket 1. They behave like retail tier sets — equip enough pieces of a set and you get a 2-piece and 4-piece bonus — but with two twists:

- **Spec-specific tooltips.** Hover a tier piece and the tooltip shows the bonus rows for *your* current spec, not generic text. Respec, and the displayed bonus follows your dominant talent tree.
- **Bracket-locked.** A set's bonuses apply while your level is inside the bracket's usability window. The gear is built for the bracket you're in.

This runs through a client patch (the bonus descriptions live in the MPQ) plus a server-side hook that picks the right bonus for your spec.

## Warforged + Bonus Sockets

Drops in ToT can roll **Warforged** (a Legion-style upgrade proc) and **Bonus Sockets**:

- Roughly **1 in 10** drops from ToT bosses come in as **Warforged** — a stat-boosted version of the item, flagged with a gold "Warforged" suffix and an extra enchantment line in the tooltip.
- Items can also roll an **extra socket**, giving build flexibility you wouldn't get from the base item.

These make farming worthwhile inside a single bracket — the chase isn't "the next tier," it's a better version of the gear you're already using.

## Blackfathom Deeps raid

The classic Blackfathom Deeps dungeon is retuned as a **Bracket-1 raid** — a group-content centerpiece scaled for the level band, with its own loot table feeding the tier sets and Warforged drops.

## The client patch

All of the client-side pieces — the tier-set tooltip rows, the Warforged display, the login-screen branding — ship as a **single composed MPQ**. Players download one file, drop it into their WoW `Data/` folder, and they're set. It's additive (it doesn't replace any existing patch) and it loads last so ToT's overrides win.

→ **[Player install guide](https://github.com/threadsoftime/threads-of-time/blob/dev/docs/player-install.md)**

## Under the hood

The client patch is assembled by ToT's release pipeline from each module's contributions — DBC additions, UI Lua, and FrameXML overrides — with collision detection so two modules can't silently clash. Operators don't build it by hand; it's produced as a release artifact and players just install it.
