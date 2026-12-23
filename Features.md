# Features

> Applies to Player Activity View 2.0.1 (NeoForge 1.21.1, 26.1.2 and 26.2), 1.0.1 (NeoForge 26.3), 1.0.1 (Forge 1.21.1, 26.1.2, 26.2 and 26.3), 1.0.8 (Fabric 26.2), 0.0.0-beta.8 (Fabric 26.1.2) and 0.0.0-beta.4 (Fabric 1.21.1 and 26.3).

Player Activity View adds no content of its own. Everything it does is visual feedback about
*other players*, drawn on their model or your screen.

The NeoForge and Forge builds are a complete rewrite; the Fabric builds still use the earlier code.
Where they behave differently, this page says so.

## Typing indicators

When a player types in chat, in a book or on a sign, animated particles appear above their head and
an on-screen "is typing" message names them.

On Fabric the typing speed is sent too, and the message text, its position and the "several people
are typing" fallback are configurable.

## GUI visualizer

When a player opens an interface, nearby players see **which** interface it is: inventory, chest,
crafting table, furnace, enchanting table, anvil, beacon, brewing stand, dispenser, horse,
grindstone, hopper, loom, villager trading or command block. Anything else is shown as a generic
interface on NeoForge and Forge, and as a chest on Fabric.

## Live screen mirror

Beyond naming the interface, the mod can show **an actual image of it**: the open menu is captured,
cropped and shown as a small tilted panel held in front of the player. Read [Privacy](Privacy)
before using it on a public server.

**NeoForge and Forge**

- On by default. `mirrorShare` controls whether you send yours, and `mirrorDisplay` whether you see
  other people's.
- The crop follows the screen: the panel and slots of inventories and containers, the chat area with
  its visible history, or the buttons of the pause menu.
- It refreshes while the menu is open, at up to 2 frames per second and 256 pixels by default.
- Panels are drawn up to 48 blocks away by default (`maxRenderDistance`), and only for players in
  your line of sight.

**Fabric**

- Only the initial image is sent by default; it does not follow later changes in the menu.
- Default range: **10 blocks**, set by the server.
- The send rate, crop and blur are configured on the server.

## Idle detection

A player without input for the configured time is marked idle, with an icon **above their head** and
in the **tab player list**.

| Build | Default timeout | Option |
| --- | --- | --- |
| NeoForge and Forge | 60 seconds | `idleTimeoutSeconds` (client) |
| Fabric | 6000 ticks (5 minutes) | `ticksToMarkPlayerIdle` (common) |

The Fabric builds can also announce idle changes in chat, which is off by default.

## Inventory transfer animations

When items move between a player and a container, animated item particles fly between them.

## Arm animations

Players using an interface get arm movement, so a third-person view of someone at a crafting table
shows them working rather than standing frozen. Poses can be tuned per item: see
[Configuration](Configuration).

## Sounds (Fabric only)

Two audio cues, both on by default: one when a player opens an interface, and a quieter one when they
click inside it.

## Privacy controls

Every feature above can be switched off by the server. What each client setting stops is explained
on [Privacy](Privacy).
