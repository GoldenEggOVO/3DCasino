<h1 align="center"><img src="docs/images/arcade-marquee.png" width="864" alt="3DCasino"></h1>

<p align="center"><a href="https://github.com/GoldenEggOVO/3DCasino/releases/tag/v1.0.0">Download 1.0.0</a> · <a href="docs/playing.md">Player guide</a> · <a href="docs/server.md">Server guide</a> · <a href="README.zh-CN.md">简体中文</a></p>

Place **12 playable arcade and casino machines** in your Minecraft world. Drop a ball through Plinko, guide a penguin across the river or play Blackjack using the controls on the cabinet.

<p align="center">
  <a href="docs/images/slots.png"><img src="docs/images/slots.png" width="48%" alt="Slots cabinet with three reels and a Spin button"></a>
  <a href="docs/images/plinko.png"><img src="docs/images/plinko.png" width="48%" alt="Plinko cabinet with a peg board and payout slots"></a>
  <br><em>Slots and Plinko · resource-pack model previews</em>
</p>

## <img src="docs/images/icon.png" width="24" height="24" alt=""> On the arcade floor

| Type | Machines |
| --- | --- |
| Cards and numbers | Blackjack, HiLo, Keno |
| Reels, wheels and pins | Slots, Money Wheel, Wheel of Fortune, Plinko |
| Races and risk-taking | Duck Race, Penguin Cross, Dragon Tower, Mines, Crash |

Play using the buttons on the machine. Sneak and right-click to open its settings. Each player starts with a stake of **0**. Servers that enable positive stakes need Vault and an economy provider.

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

## Quick start

Use **Java 25** and a supported Minecraft 26.x build of Paper, Purpur, Spigot, CraftBukkit or Folia. Check the [tested versions](docs/server.md#compatibility) for your server.

1. Download [`3DCasino-1.0.0.jar`](https://github.com/GoldenEggOVO/3DCasino/releases/download/v1.0.0/3DCasino-1.0.0.jar).
2. Stop the server, place the JAR in `plugins/` and start the server.
3. As an administrator, run `/3dcasino create slots` in game to place the first machine. Players can open the catalog with `/3dcasino`.

Players can join with a vanilla client. The JAR includes the optional artwork pack. With CraftEngine installed, the default setup adds the artwork to its unified pack.

## Documentation

- [Server setup, commands and permissions](docs/server.md)
- [Customize textures and host the resource pack](docs/resource-pack.md)
- [Build from source and find the code](docs/development.md)

Code is licensed under [GPL-3.0-or-later](LICENSE). See [licenses and credits](docs/credits.md) for artwork, audio and bundled libraries.
