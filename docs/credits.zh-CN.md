# 3DCasino · 许可与署名

[返回项目首页](../README.zh-CN.md) · [English](credits.md)

插件代码使用 [GPL-3.0-or-later](../LICENSE)。规则、几何与控制器改编自 GoldenEggOVO/3DCasinoGames 0.6.0-beta.5-SNAPSHOT；文字工具来自该项目 `a4ddd20` 修订版，遵循 GPL-3.0。交付保留对应源码和声明。Gson 以 **Apache-2.0** 许可内置并重定位；Adventure 与 Kyori Option 以 MIT 许可随包提供，JOML 由服务端提供，Vault API 可选且不打入 JAR。新 Casino 不使用桌游的国际象棋、象棋、五子棋和中国跳棋规则库。

资源包牌面与蓝色牌背采用 George Blackwell 的 [Pixel Playing Cards Pack](https://georgeblackwell.itch.io/playing-cards-sprite-pack)，许可为 **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**。原始 60×84 图像位于 `resource-pack/originals/shared/textures/playing-cards/`；衍生牌面保留宽高比、采用最近邻放大并映射到机台卡牌几何。分发时须保留作者署名、许可链接和修改说明。

原版扑克含 Minecraft 26.2 客户端的僵尸、骷髅和苦力怕面部像素，纹理归 **Mojang／Microsoft** 所有，与 GPL 代码分别处理。卡牌布局、花色与凋零风格像素图案由本项目制作。带签名皮肤属性内置，API Key 和生成缓存不交付。来源、摘要和素材声明随资源源文件及 `resource-pack/licenses/` 保存。

发牌音效使用 Kenney 的 [Casino Audio 1.1](https://kenney.nl/assets/casino-audio)，按 **[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)** 分发。原始 OGG、摘要和许可证随项目保留；`3dcasino:cards.deal` 独立打包已有的单声道加工样本，仅对已成功加载资源包的玩家播放，其余玩家使用原版翻页声。本插件无需其他桌游插件提供音频，也不包含其通用出牌录音或麻将语音。
