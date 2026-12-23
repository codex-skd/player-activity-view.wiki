# Privacy

> Applies to Player Activity View 2.0.1 (NeoForge 1.21.1, 26.1.2 and 26.2), 1.0.1 (NeoForge 26.3), 1.0.1 (Forge 1.21.1, 26.1.2, 26.2 and 26.3), 1.0.8 (Fabric 26.2), 0.0.0-beta.8 (Fabric 26.1.2) and 0.0.0-beta.4 (Fabric 1.21.1 and 26.3).

Player Activity View works by **sharing what each player is doing with other players**, including an
image of the menu they have open. This page explains what is sent and how to stop it. The options
differ between the NeoForge/Forge builds and the Fabric builds.

## NeoForge and Forge

### What leaves your client

| What | Default | Client option that stops it |
| --- | --- | --- |
| That you are typing | on | `typing = false` |
| That you are idle | on | `idle = false` |
| Which interface you have open | on | `guiPanel = false` |
| An image of your open menu | on | `mirrorShare = false` |
| The item you move between you and a container | on | `inventoryAnimations = false` |

The options are in `config/player_activity_view-client.toml`. Except for `mirrorShare`, they also
turn off your own view of that feature for other players.

### About the screen mirror

- **It is on by default.**
- **It includes the chat.** While your chat is open, the image covers the visible chat history and
  the text you are writing, before you send it.
- It also covers inventories, containers and the pause menu. Item names and tooltips are readable if
  they fall inside the cropped area.
- `guiPanel = false` does **not** stop the image. Use `mirrorShare = false`.

### What the server can do

The server config applies to everyone, whatever each client has set:

| Server option | Default | Effect of `false` |
| --- | --- | --- |
| `mirror` | `true` | No screen images are captured or relayed. |
| `guiPanel` | `true` | Open interfaces are not shared. |
| `typing` | `true` | Typing is not shared. |
| `idle` | `true` | Idle state is not shared. |
| `inventoryAnimations` | `true` | Item transfers are not shared. |

`maxMirrorFps` and `maxMirrorResolution` limit how often and how sharp the images are.

### Who receives it

The server relays the data to the players whose game is tracking you, which means players near you.
`maxRenderDistance` only limits what a viewer draws; it does not limit who receives the data.

## Fabric

### What leaves your client

| What | Default | Client option |
| --- | --- | --- |
| Which interface you have open | on | `sendActiveGui = false` |
| An image of that interface | on | `dontSendDetailedGUIInfo = true` |
| How fast you are typing | on | `sendTypingSpeed = false` |
| That you went idle or came back | on | `sendIdleState = false` |
| Your relative mouse position and clicks in menus | on | `sendMouseInfo = false` |

With `dontSendDetailedGUIInfo = true` the image is neither captured nor sent, and other players see
the menu icon instead. `sendActiveGui = false` hides which interface is open as well as its image.

**Update if you use an earlier build.** Up to `1.0.7` (26.2), `0.0.0-beta.7` (26.1.2) and
`0.0.0-beta.3` (1.21.1 and 26.3), `dontSendDetailedGUIInfo` did not stop the image from being sent,
and the server passed the last image of each player to anyone who joined. The first fix needs the
updated client; the second needs the updated server.

`dontSendItemInfo = true` asks the server not to show your item transfers.

### What the server can do

| Server option | Default | Effect |
| --- | --- | --- |
| `distanceRequiredToShowGUIInfo` | `10` | Range in blocks for images, mouse movement and item transfers. A lower value is more private. |
| `showItemsBeingTransferredBetweenPlayerAndContainer` | `true` | Whether transfer animations happen. |
| `dynamicGuiDontSendConstantGUIUpdates` | `true` | Only the initial image is sent. |
| `dynamicGuiUseOldSimpleGUIVisual` | `false` | `true` shows a simple icon panel and stops the captures. |

Images, mouse movement and item transfers go to players within that distance. Which interface is
open, typing and idle state go to every player on the server.

## Recommended setups

**You do not want to share your screen**

- NeoForge and Forge: `mirrorShare = false`.
- Fabric: `dontSendDetailedGUIInfo = true`.

**A server where players did not opt in**

- NeoForge and Forge: set `mirror = false` in the server config.
- Fabric: set `dynamicGuiUseOldSimpleGUIVisual = true` in the server config.

## Where the data goes

To the server and, through it, to other players on that server. The mod uses no external service.
