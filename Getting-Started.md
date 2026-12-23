# Getting Started

> Applies to Player Activity View 2.0.1 (NeoForge 1.21.1, 26.1.2 and 26.2), 1.0.1 (NeoForge 26.3), 1.0.1 (Forge 1.21.1, 26.1.2, 26.2 and 26.3), 1.0.8 (Fabric 26.2), 0.0.0-beta.8 (Fabric 26.1.2) and 0.0.0-beta.4 (Fabric 1.21.1 and 26.3).

## Requirements

| | |
| --- | --- |
| Minecraft | 1.21.1, 26.1.2, 26.2 or 26.3 |
| Loader | NeoForge, Forge or Fabric |
| Java | 21 for 1.21.1, 25 for 26.x |
| **Required mods** | **none** on NeoForge and Forge; **Fabric API** on Fabric |

## Install it

Drop the JAR in `mods/`. There is nothing to configure to make it work.

**NeoForge and Forge:** install the same build on the client and on the server.

**Fabric:** the mod is meant for both sides.

| Install | What happens |
| --- | --- |
| **Client only** | Without the mod on the server, activity is not relayed between players. |
| **Server only** | A client without the mod has nothing to render. |
| **Both** | Everyone sees everyone. |

## Checking that it works

You need two players. Have one open their inventory while the other watches from nearby: a small
tilted panel appears in front of them. To test the typing indicator, open chat and start typing
while another player is watching you.

## The command

```
/player_activity_view reloadJSON
```

Reloads the arm-adjustment file without restarting. See [Configuration](Configuration) for the file
used by each build.

## If the mirror panel does not appear

**NeoForge and Forge**

1. **Sharing is off.** The other player needs `mirrorShare = true`, and you need
   `mirrorDisplay = true` and `guiPanel = true`.
2. **The server disabled it.** Check `mirror` and `guiPanel` in the server config.
3. **You are too far away or have no line of sight.** Panels are drawn up to `maxRenderDistance`
   blocks (48 by default).

**Fabric**

1. **You are too far away.** The default distance is **10 blocks**
   (`distanceRequiredToShowGUIInfo`, set by the server).
2. **The detailed panel is off.** Either the other player set `dontSendDetailedGUIInfo`, or the
   server enabled `dynamicGuiUseOldSimpleGUIVisual`.
3. **It is not updating.** By default only the *initial* image is sent, not every change.
4. **Shaders are interfering.** See [Compatibility](Compatibility).

## Uninstalling

Remove the JAR. It adds no blocks, items or world data, so there is nothing to clean up.
