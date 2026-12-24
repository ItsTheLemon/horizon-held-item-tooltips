# Held Item Tooltips for Horizon

Shows enchantments, potion effects and other tooltip lines above the hotbar when you switch items.

This is an unofficial port of the Fabric mod **[Held Item Tooltips](https://modrinth.com/mod/held-item-tooltips)** by **Fuzss** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-held-item-tooltips/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/held-item-tooltips> |
| Source code | <https://github.com/Fuzss/held-item-tooltips> |

![An enchanted netherite sword](screenshots/slot1.jpg)

## What it does

- **More than the name.** Switch to an item and its enchantments, potion effects, contents and other tooltip lines show above the hotbar.
- **Long tooltips stay short.** After the line limit it says how many more there are.
- **Make it yours.** Line limit, size, position, background, time on screen, and what kinds of lines to show.

## How to use it

Open **Options > Mods > Held Item Tooltips > Config**.

## Screenshots

All taken in game with this port.

| ![A potion of swiftness](screenshots/slot3.jpg) |
| --- |
| A potion of swiftness |
| ![A pickaxe](screenshots/slot4.jpg) |
| A pickaxe |
| ![An enchanted book](screenshots/slot5.jpg) |
| An enchanted book |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `helditemtooltips-26.3.0-horizon.1.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-held-item-tooltips/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-held-item-tooltips`

## Credits and licence

- **Held Item Tooltips** by Fuzss, MPL-2.0. 
- **Puzzles Lib and Forge Config API Port** by Fuzss ([MPL-2.0](https://github.com/Fuzss/puzzleslib)), ported along with it.
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MPL-2.0**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth), [LICENSE-configscreen](LICENSE-configscreen), [LICENSE-forge](LICENSE-forge), [LICENSE-night-config](LICENSE-night-config). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
