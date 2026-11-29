<h1 align="center"><img src="docs/images/arcade-marquee.png" width="864" alt="3DCasino"></h1>

<p align="center"><a href="https://github.com/GoldenEggOVO/3DCasino/releases/tag/v1.0.0">下载 1.0.0</a> · <a href="docs/playing.zh-CN.md">玩家指南</a> · <a href="docs/server.zh-CN.md">服主指南</a> · <a href="README.md">English</a></p>

在 Minecraft 世界里摆放 **12 种可玩的街机与赌场机台**。让弹珠穿过钉阵落槽，带企鹅一步步过河，或在 21 点机台前决定要牌还是停牌。

<p align="center">
  <a href="docs/images/slots.png"><img src="docs/images/slots.png" width="48%" alt="带有转轴和旋转按钮的老虎机"></a>
  <a href="docs/images/plinko.png"><img src="docs/images/plinko.png" width="48%" alt="设有钉阵和底部落槽的弹珠机"></a>
  <br><em>老虎机与弹珠机 · 资源包模型预览</em>
</p>

## <img src="docs/images/icon.png" width="24" height="24" alt=""> 可以玩哪些机台

| 类型 | 机台 |
| --- | --- |
| 纸牌与数字 | 21 点、高低骰子、选数字（基诺） |
| 转轴、转盘与弹珠 | 老虎机、金钱轮、幸运轮、弹珠 |
| 竞速与闯关 | 赛鸭、企鹅过河、龙塔、扫雷、爆点 |

直接点击机台上的按钮游玩。潜行并右键机台可以打开设置，每位玩家的起始金额都是 **0**。服务器若开放正金额玩法，需要安装 Vault 并接入经济插件。

<p align="center"><img src="docs/images/arcade-divider.png" width="320" alt=""></p>

## 快速开始

服务端使用 **Java 25**，支持 Paper、Purpur、Spigot、CraftBukkit 和 Folia 的指定 Minecraft 26.x 版本。安装前可查阅[各服务端的兼容版本](docs/server.zh-CN.md#兼容性)。

1. 下载 [`3DCasino-1.0.0.jar`](https://github.com/GoldenEggOVO/3DCasino/releases/download/v1.0.0/3DCasino-1.0.0.jar)。
2. 停服，把 JAR 放入 `plugins/`，再启动服务器。
3. 管理员可在游戏内输入 `/3dcasino create slots` 放置第一台老虎机。玩家输入 `/3dcasino` 即可打开机台目录。

玩家使用原版客户端即可加入。JAR 内置可选资源包；安装 CraftEngine 后，默认会把素材加入它的统一资源包。

## 文档

- [服务端配置、命令与权限](docs/server.zh-CN.md)
- [替换贴图与分发资源包](docs/resource-pack.zh-CN.md)
- [从源码构建与查找代码](docs/development.zh-CN.md)

代码采用 [GPL-3.0-or-later](LICENSE)。美术、音效与第三方库的授权见[许可与署名](docs/credits.zh-CN.md)。
