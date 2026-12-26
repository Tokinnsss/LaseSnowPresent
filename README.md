# LaseSnowPresent

[Download 1.1.0](https://github.com/Tokinnsss/LaseSnowPresent/releases/tag/v1.1.0) · [Issues](https://github.com/Tokinnsss/LaseSnowPresent/issues)

A winter treasure hunt. Admins hide presents in snowdrifts, players find them by the sound of bells and dig them out with a brush.

## Features

- Snowdrifts with presents. Place a drift with a special block, right-click it and put in any items. Everyone who finds the present gets their own copy.
- Digging with a brush. The present rises out of the snow stroke by stroke, and slowly sinks back if the player stops.
- Bells in the snow. A quiet melody plays from the nearest present the player has not found yet.
- Personal collection. A found present disappears only for the player who found it. Several players can dig the same drift at once.
- Rewards. Commands for every present and a separate reward for the full collection, given once.
- Festive brush. A special brush with its own crafting recipe. By default any brush works.
- Easy to repeat. Change collection-id in the config and the hunt starts again for everyone in the same places.
- Leaves no trace. Drifts are not saved into the world files, one command removes them all.

## Commands

- `/lsp` — how many presents you have found
- `/lsp tools` — get the tools: place, remove, brush
- `/lsp start` — start the event
- `/lsp stop` — stop the event
- `/lsp list [page]` — list of drifts, click to teleport
- `/lsp reset <player>` — reset a player's collection
- `/lsp clear confirm` — remove all drifts with their items
- `/lsp reload` — reload config and messages
Permissions: lasesnowpresent.use (everyone by default), lasesnowpresent.admin (operators). Full command name: /lasesnowpresent, also /prismsp.

## Notes

- Until /lsp start only admins see the drifts.
- Players dig in survival mode, the brush does not work in adventure mode.
- Bedrock players are supported through Geyser: they see a layer of snow with a present head in it.
- Messages are in Russian and can be changed in messages.yml.

## Requirements

- Paper or Purpur 26.3, tested on Purpur 26.3
- Java 25+
- Geyser-Spigot (optional)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseSnowPresent-1.1.0.jar`

## Gallery

![LaseSnowPresent 1](gallery/1.jpg)

![LaseSnowPresent 2](gallery/2.jpg)

![LaseSnowPresent 3](gallery/3.jpg)

![LaseSnowPresent 4](gallery/4.jpg)

## License

All Rights Reserved.
