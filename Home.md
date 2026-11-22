# Player Activity View

See what other players are doing at a glance — typing, idling, browsing menus, crafting — rendered live on their in-game model.

Player Activity View answers the two questions every multiplayer session has: *is that person still there?* and *what are they up to?* A player who is typing gets animated particles above their head. A player who has been still for five minutes is marked idle, in the world and in the tab list. A player who opens a chest shows what chest, held in front of them as a small tilted panel that anyone nearby can see.

Source: <https://github.com/codex-skd/player-activity-view>
Issues: <https://github.com/codex-skd/player-activity-view/issues>

## Versions

| Minecraft | Loader | Version | Status |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259 | 1.0.4 | Released |
| 1.21.1 | Forge 52.1.16 | 0.0.0-beta.1 | Beta |
| 1.21.1 | Fabric 0.19.5 + Fabric API | 0.0.0-beta.1 | Beta |
| 26.1.2 | NeoForge 26.1.2.78 | 1.0.5 | Released |
| 26.1.2 | Forge 64.1.4 | 0.0.0-beta.1 | Beta |
| 26.1.2 | Fabric 0.19.5 + Fabric API | 0.0.0-beta.5 | Beta |
| 26.2 | NeoForge 26.2.0.57 | 1.1.3 | Released |
| 26.2 | Forge 65.1.4 | 0.0.0-beta.1 | Beta |
| 26.2 | Fabric 0.19.3 + Fabric API | 1.0.5 | Released |
| 26.3 | NeoForge 26.3.0.26-beta | 0.0.0-beta.1 | Beta |
| 26.3 | Forge 66.0.11 | 0.0.0-beta.1 | Beta |
| 26.3 | Fabric 0.19.5 + Fabric API | 0.0.0-beta.1 | Beta |

The 1.21.1 build requires **Java 21**; the 26.x builds require **Java 25**.

Available in 12 languages: English, Spanish (Spain and Mexico), Portuguese (Brazil), French, German, Italian, Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional Chinese.

## At a glance

| | |
| --- | --- |
| Dependency on other mods | **none** |
| Network traffic | yes — this mod broadcasts what players are doing |
| Server-side install | optional but recommended |
| Items, blocks, recipes | **none** |

## Read this first

This mod's whole purpose is to show other players what someone is doing, including **a live preview of the menu they have open**. That is genuinely useful and it is also the reason the config exists.

**If you are installing this on a server where players may not expect it, read [Privacy](Privacy) before you do.** Every feature can be disabled, per client and per server.

## Where to start

- [Getting Started](Getting-Started) — install, and who needs it.
- [Features](Features) — what it shows, and the 20 interface states it recognises.
- [Privacy](Privacy) — what leaves your client, and how to stop it.
- [Configuration](Configuration) — the three config files and their defaults.
- [Compatibility](Compatibility) — including shader interactions and the one-sided install question.
- [Credits and License](Credits-and-License).

---

Player Activity View is by Stalking Dragons, released under All Rights Reserved. Originally inspired by WATUT (What Are They Up To) by Corosus; this is an independent ground-up rewrite and is not affiliated with or endorsed by Corosus.
