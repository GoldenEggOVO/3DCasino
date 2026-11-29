<p align="center"><a href="README.zh-CN.md" lang="zh-CN">简体中文</a></p>

<a name="3dcasino"></a>
<p align="center"><img src="docs/images/arcade-marquee.png" width="864" alt="3DCasino"></p>

<p align="center">
  <a href="https://github.com/GoldenEggOVO/3DCasino/releases/tag/v1.0.0"><img src="docs/images/readme/github.png" width="110" alt="Download 3DCasino 1.0.0 on GitHub"></a>
  <a href="docs/changelog.md"><img src="docs/images/readme/changelog.png" width="154" alt="Read the changelog"></a>
  <a href="docs/playing.md"><img src="docs/images/readme/player-guide.png" width="178" alt="Player guide"></a>
  <a href="docs/server.md"><img src="docs/images/readme/server-guide.png" width="178" alt="Server guide"></a>
  <a href="https://ko-fi.com/goldeneggovo"><img src="docs/images/readme/ko-fi.png" width="100" alt="Support GoldenEggOVO on Ko-fi"></a>
</p>

Place **12 playable arcade and casino machines** in your Minecraft world. Drop a ball through Plinko, guide a penguin across the river or play Blackjack using the controls on the cabinet.

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

### <img src="docs/images/icon.png" width="28" alt=""> Explore the arcade floor

Click the controls on a machine to play. Sneak and right-click it to open settings. Each player starts with a stake of **0**. Positive stakes require Vault and an economy provider.

#### <img src="docs/images/readme/reels.png" width="28" alt=""> Reels, wheels and pins

Spin the three reels on Slots, or drop a ball through twelve rows of pins on Plinko. On Money Wheel you pick a number before the spin. Wheel of Fortune also belongs to this group.

<p align="center">
  <a href="docs/images/slots.png"><img src="docs/images/slots.png" width="48%" alt="A slot cabinet with three reels"></a>
  <a href="docs/images/plinko.png"><img src="docs/images/plinko.png" width="48%" alt="The Plinko pegboard and its landing slots"></a>
  <br><em>Slots · Plinko · resource-pack models</em>
</p>

#### <img src="docs/images/readme/cards.png" width="28" alt=""> Cards and numbers

Hit, stand or double at the Blackjack table. In Keno, mark up to ten numbers before the draw. HiLo lets you set a threshold and guess which side the roll will land on.

<p align="center">
  <a href="docs/images/blackjack.png"><img src="docs/images/blackjack.png" width="48%" alt="Blackjack table with card area and player controls"></a>
  <a href="docs/images/keno.png"><img src="docs/images/keno.png" width="48%" alt="The Keno number-selection panel"></a>
  <br><em>Blackjack · Keno · resource-pack models</em>
</p>

#### <img src="docs/images/readme/penguin.png" width="28" alt=""> Races and risk-taking

After each safe step in Penguin Cross, collect or keep going. In Duck Race, pick a duck and watch the lanes to see which one finishes first. This group also includes Dragon Tower, Mines and Crash.

<p align="center">
  <a href="docs/images/penguin-cross.png"><img src="docs/images/penguin-cross.png" width="48%" alt="The river and path-selection buttons on Penguin Cross"></a>
  <a href="docs/images/duck-race.png"><img src="docs/images/duck-race.png" width="48%" alt="Coloured swimming lanes on the Duck Race cabinet"></a>
  <br><em>Penguin Cross · Duck Race · resource-pack models</em>
</p>

[All 12 machines, game IDs and controls](docs/playing.md)

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

<a name="install"></a>

### <img src="docs/images/readme/install.png" width="28" alt=""> Quick start

Use **Java 25** and a supported Minecraft 26.x build of Paper, Purpur, Spigot, CraftBukkit or Folia. Check the [tested versions](docs/server.md#compatibility) for your server.

1. Download [`3DCasino-1.0.0.jar`](https://github.com/GoldenEggOVO/3DCasino/releases/download/v1.0.0/3DCasino-1.0.0.jar).
2. Stop the server, place the JAR in `plugins/` and start the server.
3. As an administrator, run `/3dcasino create slots` in game to place the first machine. Players can open the catalog with `/3dcasino`.

Players can join with a vanilla client. The JAR includes the optional artwork pack. With CraftEngine installed, the default setup adds the artwork to its unified pack.

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

### <img src="docs/images/readme/guide.png" width="28" alt=""> Documentation

- [Look up a machine, its controls and game ID](docs/playing.md)
- [Set up a server, commands and permissions](docs/server.md)
- [Customize textures and host the resource pack](docs/resource-pack.md)
- [Changelog](docs/changelog.md)
- [Build from source and find the code](docs/development.md)

Code is licensed under [GPL-3.0-or-later](LICENSE). See [licenses and credits](docs/credits.md) for artwork, audio and bundled libraries.
