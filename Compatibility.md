# Compatibility

> Applies to Player Activity View 1.0.5 (NeoForge 1.21.1), 1.0.6 (NeoForge 26.1.2), 0.0.0-beta.6 (Fabric 26.1.2), 1.1.4 (NeoForge 26.2), 1.0.6 (Fabric 26.2), 0.0.0-beta.3 (NeoForge 26.3), 0.0.0-beta.2 (Fabric 26.3), 0.0.0-beta.2 (Forge 1.21.1, 26.1.2, 26.2 and 26.3) and 0.0.0-beta.2 (Fabric 1.21.1).

## Loaders

| Loader | Minecraft | Supported |
| --- | --- | --- |
| NeoForge | 1.21.1 | Yes — 21.1.259+ |
| NeoForge | 26.1.2 | Yes — 26.1.2.78+ |
| NeoForge | 26.2 | Yes — 26.2.0.57+ |
| Fabric | 26.1.2 | Yes — 0.19.5+ (beta) |
| Fabric | 26.2 | Yes — 0.19.3+ |
| NeoForge | 26.3 | Yes — 26.3.0.26-beta+ (beta) |
| Fabric | 26.3 | Yes — 0.19.5+ (beta) |
| Fabric | 1.21.1 | Yes — 0.19.5+ (beta) |
| Forge | 1.21.1 | Yes — 52.1.16+ (beta) |
| Forge | 26.1.2 | Yes — 64.1.4+ (beta) |
| Forge | 26.2 | Yes — 65.1.4+ (beta) |
| Forge | 26.3 | Yes — 66.0.11+ (beta) |

The 1.21.1 build requires Java 21; the 26.x builds require Java 25.

## Dependencies

**None** on NeoForge and Forge. The Fabric builds require **Fabric API**. No other mods, no libraries, no
CoroUtil — the dependency on WATUT's original helper mod was removed in the rewrite.

## Version status

NeoForge 1.21.1 (`1.0.5`), NeoForge 26.1.2 (`1.0.6`), NeoForge 26.2 (`1.1.4`) and Fabric 26.2
(`1.0.6`) are stable releases. Fabric 26.1.2 (`0.0.0-beta.6`), NeoForge 26.3 (`0.0.0-beta.3`),
Fabric 26.3 (`0.0.0-beta.2`), the four Forge builds (1.21.1, 26.1.2, 26.2 and 26.3, all
`0.0.0-beta.2`) and Fabric 1.21.1 (`0.0.0-beta.2`) are in beta.

The Forge and Fabric builds have no in-game configuration screen; they are configured through
their config files (see [Configuration](Configuration)).

## Shaders

**The mod ships its own GLSL shaders** — a particle shader and a three-pass separable blur used for
the mirror panel's soft edge. That is what gives the crop its anti-aliased look instead of a hard
jagged circle.

Consequences:

- It renders correctly **with or without a shaderpack** enabled.
- Shaderpack authors should note that it registers its own shader programs. It does not replace or
  conflict with vanilla programs, but a very strict shaderpack can affect how its particles appear.
- Turning shaders off entirely disables the mod's blur; the mirror still renders, just with a harder
  edge.

## Resource packs and languages

The mod ships 34 translation keys, covering the config screen labels and item group, in 12
languages: English, Spanish (Spain and Mexico), Portuguese (Brazil), French, German, Italian,
Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional Chinese. Any resource pack can
override them or add another locale in the usual way.

On NeoForge the labels are shown in the in-game configuration screen. The Forge and Fabric builds
include the same files but have no configuration screen, so the translations are not visible there
yet.

## Performance

The expensive part is the mirror panel, not the rest:

- **Idle detection, typing indicators and tab-list markers are essentially free.**
- **Arm animations are cheap** — a pose change on a nearby player model.
- **The GUI mirror is the cost.** Capturing and uploading a screen image is real work, which is why
  it is rate-limited and range-limited by default.

If you are running this on a server and see frame or network issues, the first thing to raise is
`dynamicGuiTickSendRateOfGUIUpdates`, or to enable `dynamicGuiDontSendConstantGUIUpdates` if it is
off. Turning `dynamicGuiDisableBackgroundRendering` off makes the panel look better and costs
noticeably more.

`particleSizeScale` also matters: the render cost scales with the panel's area, so it is linear in
scale squared. Halving it quarters the pixel work.

## Multiplayer

| Install | Result |
| --- | --- |
| **Client only** | You see others. Your own activity is not broadcast. |
| **Server only** | Effectively nothing — a client without the mod cannot render it. |
| **Both** | Everyone sees everyone. |

A server-side install is how you *restrict* what clients broadcast, since the server config is
synced to everyone. See [Privacy](Privacy).

Nothing about this is version-locked: a 1.21.1 client and a 26.2 client on the same server each
render what they can and ignore what they cannot.

## Known issues

**The mirror panel can look smeared or blurred at the top.** Fixed in `0.0.0-beta.4`; it was a
framebuffer feedback loop where the blur pass read a texture that was still bound as the active
render target, which is undefined behaviour in OpenGL and resolves differently per driver. If you
are on an earlier beta, upgrade.

**Unrecognised modded interfaces show as a chest.** By design — the mod has 20 known states and a
`MISC` fallback, and `showPlayerActiveGuiIfNotExactMatch` decides whether the chest is shown. If a
GUI mod you use is not covered, that is why.

## Content added

None. No items, blocks, recipes, advancements or world generation. It can be removed at any time
with nothing to clean up.