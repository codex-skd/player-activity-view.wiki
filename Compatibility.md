# Compatibility

> Applies to Player Activity View 2.0.1 (NeoForge 1.21.1, 26.1.2 and 26.2), 1.0.1 (NeoForge 26.3), 1.0.1 (Forge 1.21.1, 26.1.2, 26.2 and 26.3), 1.0.8 (Fabric 26.2), 0.0.0-beta.8 (Fabric 26.1.2) and 0.0.0-beta.4 (Fabric 1.21.1 and 26.3).

## Loaders

| Loader | Minecraft | Supported |
| --- | --- | --- |
| NeoForge | 1.21.1 | Yes — 21.1.259+ |
| NeoForge | 26.1.2 | Yes — 26.1.2.78+ |
| NeoForge | 26.2 | Yes — 26.2.0.57+ |
| Fabric | 26.1.2 | Yes — 0.19.5+ (beta) |
| Fabric | 26.2 | Yes — 0.19.3+ |
| NeoForge | 26.3 | Yes — 26.3.0.115+ |
| Fabric | 26.3 | Yes — 0.19.5+ (beta) |
| Fabric | 1.21.1 | Yes — 0.19.5+ (beta) |
| Forge | 1.21.1 | Yes — 52.1.16+ |
| Forge | 26.1.2 | Yes — 64.1.4+ |
| Forge | 26.2 | Yes — 65.1.4+ |
| Forge | 26.3 | Yes — 66.0.11+ |

The 1.21.1 build requires Java 21; the 26.x builds require Java 25.

## Dependencies

**None** on NeoForge and Forge. The Fabric builds require **Fabric API**. No other mods and no
libraries.

## Version status

NeoForge 1.21.1, 26.1.2 and 26.2 (`2.0.1`), NeoForge 26.3 (`1.0.1`), the four Forge builds (`1.0.1`)
and Fabric 26.2 (`1.0.8`) are stable releases. Fabric 26.1.2 (`0.0.0-beta.8`), Fabric 26.3
(`0.0.0-beta.4`) and Fabric 1.21.1 (`0.0.0-beta.4`) are in beta.

The NeoForge and Forge builds are a complete rewrite; the Fabric builds still use the earlier code.
No build has an in-game configuration screen: all of them are configured through their config files
(see [Configuration](Configuration)).

## Shaders

The NeoForge and Forge builds ship no shaders of their own.

**The Fabric builds ship their own GLSL shaders** — a particle shader and a three-pass separable blur used for
the mirror panel's soft edge. That is what gives the crop its anti-aliased look instead of a hard
jagged circle.

Consequences:

- It renders correctly **with or without a shaderpack** enabled.
- Shaderpack authors should note that it registers its own shader programs. It does not replace or
  conflict with vanilla programs, but a very strict shaderpack can affect how its particles appear.
- Turning shaders off entirely disables the mod's blur; the mirror still renders, just with a harder
  edge.

## Resource packs and languages

The mod is translated into 12 languages: English, Spanish (Spain and Mexico), Portuguese (Brazil),
French, German, Italian, Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional
Chinese. Any resource pack can override the texts or add another locale in the usual way.

## Performance

The expensive part is the mirror panel, not the rest:

- **Idle detection, typing indicators and tab-list markers are essentially free.**
- **Arm animations are cheap** — a pose change on a nearby player model.
- **The GUI mirror is the cost.** Capturing and uploading a screen image is real work, which is why
  it is rate-limited and range-limited by default.

On NeoForge and Forge, lower `mirrorFps` and `mirrorResolution` on the client, or cap them for everyone
with `maxMirrorFps` and `maxMirrorResolution` on the server. Setting `mirror` to `false` in the server
config turns the mirror off completely.

On Fabric, if you see frame or network issues on a server, the first thing to raise is
`dynamicGuiTickSendRateOfGUIUpdates`, or to enable `dynamicGuiDontSendConstantGUIUpdates` if it is
off. Turning `dynamicGuiDisableBackgroundRendering` off makes the panel look better and costs
noticeably more.

`particleSizeScale` (Fabric) also matters: the render cost scales with the panel's area, so it is linear in
scale squared. Halving it quarters the pixel work.

## Multiplayer

**NeoForge and Forge:** install the same build on the client and on the server.

**Fabric:**

| Install | Result |
| --- | --- |
| **Client only** | Without the mod on the server, activity is not relayed between players. |
| **Server only** | Effectively nothing — a client without the mod cannot render it. |
| **Both** | Everyone sees everyone. |

A server-side install is how you *restrict* what clients broadcast, since the server config is
synced to everyone. See [Privacy](Privacy).

The network protocol changed with the rewrite, so NeoForge `2.x` and earlier builds (`1.0.6`, `1.0.7`,
`1.1.5`) cannot be mixed between client and server.

## Known issues

**Unrecognised modded interfaces.** On NeoForge and Forge they are treated as a generic interface. On
Fabric they fall back to a chest, and `showPlayerActiveGuiIfNotExactMatch` decides whether that chest
is shown.

## Content added

None. No items, blocks, recipes, advancements or world generation. It can be removed at any time
with nothing to clean up.