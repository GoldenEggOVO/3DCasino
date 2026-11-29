<p align="center"><a href="README.md" lang="en">English</a></p>

<a name="3dcasino"></a>
<p align="center"><img src="docs/images/arcade-marquee.png" width="864" alt="3DCasino"></p>

<p align="center">
  <a href="https://github.com/GoldenEggOVO/3DCasino/releases/tag/v1.0.0"><img src="docs/images/readme/github.png" width="110" alt="在 GitHub 下载 3DCasino 1.0.0"></a>
  <a href="docs/changelog.zh-CN.md"><img src="docs/images/readme/changelog.png" width="154" alt="查看更新日志"></a>
  <a href="docs/playing.zh-CN.md"><img src="docs/images/readme/player-guide.png" width="178" alt="玩家指南"></a>
  <a href="docs/server.zh-CN.md"><img src="docs/images/readme/server-guide.png" width="178" alt="服主指南"></a>
  <a href="https://ko-fi.com/goldeneggovo"><img src="docs/images/readme/ko-fi.png" width="100" alt="在 Ko-fi 支持 GoldenEggOVO"></a>
</p>

在 Minecraft 世界里摆放 **12 种可玩的街机与赌场机台**。让弹珠穿过钉阵落槽，带企鹅一步步过河，或在 21 点机台前决定要牌还是停牌。

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

### <img src="docs/images/icon.png" width="28" alt=""> 逛逛机台

直接点机台按钮就能玩，潜行并右键机台可以打开设置。每位玩家的起始金额为 **0**；开放正金额玩法需要 Vault 和经济插件。

#### <img src="docs/images/readme/reels.png" width="28" alt=""> 转轴、轮盘与弹珠

按下老虎机的旋转键，看三列符号依次停住。弹珠机会让球穿过十二排钉子；点金钱轮时，可以先选看好的数字再转盘。这一组还有幸运轮。

<p align="center">
  <a href="docs/images/slots.png"><img src="docs/images/slots.png" width="48%" alt="带有三个转轴的老虎机"></a>
  <a href="docs/images/plinko.png"><img src="docs/images/plinko.png" width="48%" alt="显示钉阵和底部落槽的弹珠机"></a>
  <br><em>老虎机 · 弹珠 · 资源包模型预览</em>
</p>

#### <img src="docs/images/readme/cards.png" width="28" alt=""> 纸牌与数字

在 21 点决定要牌、停牌还是加倍。选数字最多可以圈十个号码再开奖；高低骰子则让你先选阈值，再猜骰子会落在哪一边。

<p align="center">
  <a href="docs/images/blackjack.png"><img src="docs/images/blackjack.png" width="48%" alt="带操作按钮与发牌区的 21 点机台"></a>
  <a href="docs/images/keno.png"><img src="docs/images/keno.png" width="48%" alt="选数字机台上的号码键盘"></a>
  <br><em>21 点 · 选数字 · 资源包模型预览</em>
</p>

#### <img src="docs/images/readme/penguin.png" width="28" alt=""> 竞速与闯关

企鹅每安全过一格，都可以收手或继续走。赛鸭先选参赛鸭，再看谁先到终点。同组还有龙塔、扫雷和爆点。

<p align="center">
  <a href="docs/images/penguin-cross.png"><img src="docs/images/penguin-cross.png" width="48%" alt="企鹅过河的河道与选路按钮"></a>
  <a href="docs/images/duck-race.png"><img src="docs/images/duck-race.png" width="48%" alt="赛鸭机台的多条彩色泳道"></a>
  <br><em>企鹅过河 · 赛鸭 · 资源包模型预览</em>
</p>

[查看全部 12 台机器的 ID 和操作](docs/playing.zh-CN.md)

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

<a name="install"></a>

### <img src="docs/images/readme/install.png" width="28" alt=""> 快速开始

服务端使用 **Java 25**，支持 Paper、Purpur、Spigot、CraftBukkit 和 Folia 的指定 Minecraft 26.x 版本。安装前可查阅[各服务端的兼容版本](docs/server.zh-CN.md#兼容性)。

1. 下载 [`3DCasino-1.0.0.jar`](https://github.com/GoldenEggOVO/3DCasino/releases/download/v1.0.0/3DCasino-1.0.0.jar)。
2. 停服，把 JAR 放入 `plugins/`，再启动服务器。
3. 管理员可在游戏内输入 `/3dcasino create slots` 放置第一台老虎机。玩家输入 `/3dcasino` 即可打开机台目录。

玩家使用原版客户端即可加入。JAR 内置可选资源包；安装 CraftEngine 后，默认会把素材加入它的统一资源包。

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

### <img src="docs/images/readme/guide.png" width="28" alt=""> 文档

- [查机台玩法和创建 ID](docs/playing.zh-CN.md)
- [配置服务端、命令与权限](docs/server.zh-CN.md)
- [替换贴图与分发资源包](docs/resource-pack.zh-CN.md)
- [更新日志](docs/changelog.zh-CN.md)
- [从源码构建与查找代码](docs/development.zh-CN.md)

代码采用 [GPL-3.0-or-later](LICENSE)。美术、音效与第三方库的授权见[许可与署名](docs/credits.zh-CN.md)。
