# 3DCasino · Licenses and credits

[Project home](../README.md) · [简体中文](credits.zh-CN.md)

Plugin code is [GPL-3.0-or-later](../LICENSE). Casino rules, geometry and controllers adapt GoldenEggOVO/3DCasinoGames 0.6.0-beta.5-SNAPSHOT; text utilities derive from its `a4ddd20` source under GPL-3.0. Corresponding source and license notices accompany the distribution. Gson is bundled and relocated under **Apache-2.0**. Adventure and Kyori Option are bundled under MIT for servers without Adventure. JOML comes from the server; Vault's API is optional and not bundled. Tabletop's chess, Xiangqi, Gomoku and Chinese Checkers libraries are not used by this Casino plugin.

Resource-pack faces and the blue card back use George Blackwell's [Pixel Playing Cards Pack](https://georgeblackwell.itch.io/playing-cards-sprite-pack), **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. Original 60×84 images are under `resource-pack/originals/shared/textures/playing-cards/`; derived faces keep the aspect ratio, use nearest-neighbor enlargement and map onto machine card geometry. Keep author credit, license links and modification notices with distributions.

Native card artwork includes Minecraft 26.2 zombie, skeleton and creeper face pixels from the client; these textures belong to **Mojang/Microsoft**, separately from the GPL code. Card layout, suits and Wither-style pixel artwork are project work. Signed skin properties are bundled; API keys and generation caches are excluded. Source details, checksums and asset notices are retained with the resource sources and in `resource-pack/licenses/`.

The card-dealing sound uses an edited mono sample from Kenney’s [Casino Audio 1.1](https://kenney.nl/assets/casino-audio), licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The original OGG, checksum and license are kept with the sources. Players who load the pack hear `3dcasino:cards.deal`; other players hear the vanilla page-turn sound.
