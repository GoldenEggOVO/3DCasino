# 3DCasino · 资源包

[返回项目首页](../README.zh-CN.md) · [English](resource-pack.md)

## 资源维护

本插件命名空间是 `3dcasino`。JAR 自动向 `plugins/CraftEngine/resources/3dcasino/` 安装默认注册，保留已有条目并补充缺少的默认项。Casino 与桌游资源分开，共用扑克牌素材在各自交付中自包含。CraftEngine 模式使用完整统一包及其现有下载服务。

升级时，插件会为旧版默认模型补齐粒子纹理，并更新旧版默认资源包的版本范围。自定义过的文件会保留。日常改图可直接编辑服务端生成的 `resource-pack/assets/3dcasino/`，然后执行 `/3dcasino reload-pack`。无效内容保留上一份可用包。请等当前构建完成再启动下一次 CraftEngine 资源包生成。机台在玩家加载成功且模型就绪后切换到资源包外观。每个插件只移除自己发出的资源包请求。

使用本地或外部托管时，JAR 自带的模型可以独立工作。没有安装 CraftEngine 的服务器可将 `rendering.mode` 设为 `mixed` 或 `resource-pack`。独立 `source: local` 需要开放 8138，或反向代理 `/3dcasino/`。`source: external` 使用与 JAR 匹配的 ZIP 并配置 URL，摘要已内置；更换资源来源或监听设置后重启。

客户端模型位于 `resource-pack/assets/3dcasino/models/item/`，同级的 `items/` 存放物品定义，`textures/` 存放图片。专用素材按 `casino/<game>/` 分类，共用扑克位于 `shared/playing_cards/`。默认注册在 `resource-pack/craftengine/`；`originals/`、`licenses/` 与 `sources.json` 保存源图和署名，原稿不打入客户端 ZIP。原版几何在 `src/main/resources/vanilla-models/casino/`，索引为 `vanilla-models/index.json`。修改带签名的原版扑克图案还需重新生成纹理并编译，普通资源重载不会替换头颅皮肤。
