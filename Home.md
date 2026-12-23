# Player Activity View

See what other players are doing at a glance — typing, idling, browsing menus, crafting — rendered live on their in-game model.

Player Activity View answers the two questions every multiplayer session has: *is that person still there?* and *what are they up to?* A player who is typing gets animated particles above their head. A player who gives no input for a while is marked idle, in the world and in the tab list. A player who opens a chest shows what chest, held in front of them as a small tilted panel that anyone nearby can see.

Source: <https://github.com/codex-skd/player-activity-view>
Issues: <https://github.com/codex-skd/player-activity-view/issues>

## Versions

| Minecraft | Loader | Version | Status |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259 | 2.0.1 | Released |
| 1.21.1 | Forge 52.1.16 | 1.0.1 | Released |
| 1.21.1 | Fabric 0.19.5 + Fabric API | 0.0.0-beta.3 | Beta |
| 26.1.2 | NeoForge 26.1.2.78 | 2.0.1 | Released |
| 26.1.2 | Forge 64.1.4 | 1.0.1 | Released |
| 26.1.2 | Fabric 0.19.5 + Fabric API | 0.0.0-beta.7 | Beta |
| 26.2 | NeoForge 26.2.0.57 | 2.0.1 | Released |
| 26.2 | Forge 65.1.4 | 1.0.1 | Released |
| 26.2 | Fabric 0.19.3 + Fabric API | 1.0.7 | Released |
| 26.3 | NeoForge 26.3.0.115 | 1.0.1 | Released |
| 26.3 | Forge 66.0.11 | 1.0.1 | Released |
| 26.3 | Fabric 0.19.5 + Fabric API | 0.0.0-beta.3 | Beta |

The 1.21.1 build requires **Java 21**; the 26.x builds require **Java 25**.

Available in 12 languages: English, Spanish (Spain and Mexico), Portuguese (Brazil), French, German, Italian, Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional Chinese.

## At a glance

| | |
| --- | --- |
| Dependency on other mods | **none** (Fabric API on Fabric) |
| Network traffic | yes — this mod broadcasts what players are doing |
| Server-side install | required: install it on both sides |
| Items, blocks, recipes | **none** |

## Read this first

This mod's whole purpose is to show other players what someone is doing, including **a live preview of the menu they have open**. That is genuinely useful and it is also the reason the config exists.

**If you are installing this on a server where players may not expect it, read [Privacy](Privacy) before you do.** It explains what is sent by default and which options stop it, per client and per server.

## Where to start

- [Getting Started](Getting-Started) — install, and who needs it.
- [Features](Features) — what it shows, and the interfaces it recognises.
- [Privacy](Privacy) — what leaves your client, and how to stop it.
- [Configuration](Configuration) — the config files of each build and their defaults.
- [Compatibility](Compatibility) — loaders, shaders, performance and multiplayer.
- [Credits and License](Credits-and-License).

---

Player Activity View is by Stalking Dragons, released under the MIT License.
