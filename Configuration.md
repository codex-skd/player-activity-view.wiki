# Configuration

> Applies to Player Activity View 2.0.1 (NeoForge 1.21.1, 26.1.2 and 26.2), 1.0.1 (NeoForge 26.3), 1.0.1 (Forge 1.21.1, 26.1.2, 26.2 and 26.3), 1.0.7 (Fabric 26.2), 0.0.0-beta.7 (Fabric 26.1.2) and 0.0.0-beta.3 (Fabric 1.21.1 and 26.3).

The NeoForge and Forge builds are a complete rewrite and share one set of options. The Fabric builds
still use the earlier code, with different files and option names. **No build has an in-game
configuration screen**: edit the config files.

## NeoForge and Forge

### Files

| File | Location | Purpose |
| --- | --- | --- |
| `player_activity_view-client.toml` | `<gamedir>/config/` | What you share and what you see. |
| `player_activity_view-synced.toml` | `<gamedir>/config/` (NeoForge 26.3) | Server limits. |
| `player_activity_view-server.toml` | `<gamedir>/config/` (NeoForge 1.21.1, 26.1.2 and 26.2) | Server limits. |
| `player_activity_view-server.toml` | `<world>/serverconfig/` (Forge) | Server limits. |
| `player_activity_view_arms.json` | `<gamedir>/config/` | Per-item arm adjustments. |

### Client: `[features]`

| Option | Default | Meaning |
| --- | --- | --- |
| `typing` | `true` | Show the typing activity. |
| `idle` | `true` | Show idle activity. |
| `guiPanel` | `true` | Show the GUI kind panel. |
| `mirrorShare` | `true` | Share your own GUI mirror with nearby players. Set to `false` to stop sending it. |
| `mirrorDisplay` | `true` | Display GUI mirrors received from other players. |
| `inventoryAnimations` | `true` | Show inventory transfer effects. |
| `armAnimations` | `true` | Show other players' arm poses. |
| `hudText` | `true` | Show the nearby typing message. |

`mirrorShare` replaces the older `mirrorCapture` key, which is ignored.

### Client: `[timing]`

| Option | Default | Range | Meaning |
| --- | --- | --- | --- |
| `idleTimeoutSeconds` | `60` | 1–3600 | Seconds without input before becoming idle. |
| `mirrorFps` | `2` | 1–10 | Requested GUI mirror frame rate. |
| `mirrorResolution` | `256` | 16–512 | Requested maximum mirror width and height. |
| `maxRenderDistance` | `48` | 8–256 | Maximum distance for activity effects, in blocks. |

### Server: `[allowedFeatures]`

Master switches applied to everyone on the server, all `true` by default: `typing`, `idle`,
`guiPanel`, `mirror`, `inventoryAnimations`, `armAnimations` and `hudText`.

### Server: `[limits]`

| Option | Default | Range | Meaning |
| --- | --- | --- | --- |
| `maxMirrorFps` | `2` | 1–10 | Maximum accepted mirror frame rate per player. |
| `maxMirrorResolution` | `256` | 16–512 | Maximum accepted mirror width and height. |

### Arm adjustments

`player_activity_view_arms.json` has a `version` (`1`) and an `items` object that maps an item ID to
`offsetX`, `offsetY`, `offsetZ` (−4 to 4) and `rotationX`, `rotationY`, `rotationZ` (−360 to 360).

`/player_activity_view reloadJSON` reloads the file and needs operator permission. It reloads the
copy of the game that runs the server, so on a dedicated server restart your client to pick up
changes to your own file.

## Fabric

The three configs are stored as JSON files in `<gamedir>/config/`:
`player_activity_view-common.json`, `player_activity_view-client.json` and
`player_activity_view-server.json`.

### `player_activity_view-common.json`

Shared by both sides. Two options:

| Option | Default | Meaning |
| --- | --- | --- |
| `announceIdleStatesInChat` | `false` | Post a chat message whenever someone's idle state changes. |
| `ticksToMarkPlayerIdle` | `6000` | Idle timeout in ticks. 6000 = 5 minutes. |

`0` marks a player idle the instant they stop moving. The default of 5 minutes is long enough that
brief pauses — reading a chat message, looking at something — do not trip it.

Chat announcements are off by default on purpose: on a busy server every idle transition becomes a
message, and it quickly becomes noise nobody reads.

### `player_activity_view-client.json`

Everything about what you broadcast and what you draw. The options that matter most:

#### Not sending anything

| Option | Default | Meaning |
| --- | --- | --- |
| `dontSendDetailedGUIInfo` | `false` | `true` stops detailed GUI information being sent. |
| `dontSendItemInfo` | `false` | `true` stops item-transfer information being sent. |
| `sendMouseInfo` | `true` | Sends relative mouse position and clicks, for arm animations. |
| `sendTypingSpeed` | `true` | Sends the calculated typing rate, not just "typing". |
| `sendActiveGui` | `true` | Sends which interface is open. |
| `sendIdleState` | `true` | Sends idle and return-to-active transitions. |

See [Privacy](Privacy) for what each of these actually transmits.

#### What you display

| Option | Default |
| --- | --- |
| `showPlayerAnimations` | `true` |
| `showPlayerAnimation_Typing` | `true` |
| `showPlayerAnimation_Idle` | `true` |
| `showPlayerAnimation_Gui` | `true` |
| `showPlayerActiveNonChatGui` | `true` |
| `showPlayerActiveChatGui` | `true` |
| `showPlayerActiveGuiIfNotExactMatch` | `true` |
| `showIdleStatesInPlayerList` | `true` |
| `showIdleStatesInPlayerAboveHead` | `true` |
| `showGuisForYourOwnPlayerIn3rdPerson` | `true` |
| `playScreenOpenSounds` | `true` |
| `playMouseClickSounds` | `true` |

`showPlayerAnimations` is the master switch — setting it `false` disables all animations at once.
The rest are per-feature.

`showPlayerActiveGuiIfNotExactMatch` decides what happens with a modded interface the mod does not
recognise: `true` falls back to showing a chest, `false` shows nothing. **If you run many GUI mods
and keep seeing a chest icon on people who are clearly not at a chest, this is the option.**

#### The typing message

| Option | Default | Meaning |
| --- | --- | --- |
| `screenTypingVisible` | `true` | Show the typing line on the chat screen. |
| `screenTypingText` | `" is typing"` | Text after the player's name. |
| `screenTypingMultiplePlayersText` | `"Several people are typing"` | Shown instead when the line gets long. |
| `screenTypingCharacterLimit` | `50` | Length at which it switches. Range 1–200. |
| `screenTypingRelativePosition_X` | `0` | Horizontal offset. Range −1000–1000. |
| `screenTypingRelativePosition_Y` | `0` | Vertical offset. Range −1000–1000. |

#### The mirror panel

| Option | Default | Range |
| --- | --- | --- |
| `particleSizeScale` | `1.0` | 0.5–3.0 |
| `tickReceiveAndRenderRateOfGUIUpdates` | `10` | 1–100 |

`particleSizeScale` is capped at 3.0 deliberately, so the panel cannot be scaled up to fill the
screen.

### `player_activity_view-server.json`

**Synced to every client**, so these override local preferences. The server owner decides what is
broadcast.

| Option | Default | Meaning |
| --- | --- | --- |
| `distanceRequiredToShowGUIInfo` | `10` | How close another player must be, 1–100. |
| `showItemsBeingTransferredBetweenPlayerAndContainer` | `true` | Transfer animations. |
| `dynamicGuiDontSendConstantGUIUpdates` | `true` | Only send the initial image. |
| `dynamicGuiTickSendRateOfGUIUpdates` | `10` | Ticks between updates. Range 0–100. |
| `dynamicGuiBlurLevel` | `1` | 0–2, prevents crop-edge aliasing. |
| `dynamicGuiSizeRadiusInPixelsToShow` | `112.0` | Circle crop radius. `-1` disables the crop. Range −1.0–512.0. |
| `dynamicGuiShowClientsEntireScreen` | `false` | Whole screen instead of circle. |
| `dynamicGuiDisableBackgroundRendering` | `true` | Skip the GUI background. |
| `dynamicGuiUseOldSimpleGUIVisual` | `false` | Revert to the simpler panel. |

The same visual toggles exist here as on the client — `showPlayerAnimations`, the per-feature
animation switches, `showIdleStatesInPlayerList`, `showIdleStatesInPlayerAboveHead`,
`screenTypingVisible`, `playScreenOpenSounds`, `playMouseClickSounds`.

### Arm adjustments

```
<gamedir>/config/player_activity_view-item-arm-adjustments.json
```

Holds `held_item_arm_adjustments`: a list of rules that set the arm pose for a given item, so that
holding a specific tool looks right instead of using the generic pointing pose. Each rule has a
`filters` list of item IDs and an `adjustment` object of hand positions.

Reload it without restarting:

```
/player_activity_view reloadJSON
```

### One caveat about the server config

The server config is unloaded on the title screen and until a world is joined. The mod handles
this by reading declared defaults until the config is actually loaded, so a client sitting in the
main menu renders correctly and does not throw. Worth knowing because it means a server config
change is not visible to a player who has not joined a world yet.