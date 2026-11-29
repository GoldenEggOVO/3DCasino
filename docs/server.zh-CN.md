# 3DCasino · 服主指南

[返回项目首页](../README.zh-CN.md) · [English](server.md)

## 兼容性

**3DCasino 1.0.0** 使用 Java 25。下列服务端共用同一个 JAR。

| 服务端 | 已实测的 Minecraft 版本 |
| --- | --- |
| Paper | 26.1.1、26.1.2、26.2、26.3 |
| Purpur | 26.1.2、26.2、26.3 |
| Spigot／CraftBukkit | 26.1、26.1.1、26.1.2、26.2、26.3 |
| Folia | 26.1.2、26.2、26.3 |

每种组合均验证了十二种机台、四个摆放朝向、Dialog 输入和重启恢复。Folia 还验证了玩家往返不同区域的机台，并检查扣款和入账在负责该玩家的线程上执行。

## 安装

1. 从 [1.0.0 发布页](https://github.com/GoldenEggOVO/3DCasino/releases/tag/v1.0.0) 下载插件 JAR 和可选资源包。
2. 干净停服，替换前备份插件数据。
3. 在 `plugins/` 保留一个着色后的 `3DCasino-1.0.0.jar`，不要安装 `original-*.jar`。
4. 启动后运行 `/3dcasino`。管理员可在游戏菜单或通过 `/3dcasino create <game>` 放置机台。

## 指令与权限

| 玩家命令 | 功能 |
| --- | --- |
| `/3dcasino [menu]` | 打开游戏目录 |
| `/3dcasino settings` | 打开设置，包含资源包开关 |
| `/3dcasino create <game> [skin-id]` | 放置机台；仅管理员 |
| `/3dcasino remove [game]` | 拆除自己的空闲机台；管理员可管理附近机台 |
| `/3dcasino reload-models` | 重载自定义机台定义；仅管理员 |
| `/3dcasino reload` | 重载配置与翻译；仅管理员 |
| `/3dcasino reload-pack` | 重建可编辑资源；仅管理员 |

`3dcasino.use` 默认授予所有人，`3dcasino.admin` 默认授予管理员。命令需要玩家执行；渲染模式、资源来源和集成变更需要重启。本插件不提供 PlaceholderAPI 扩展。

## 配置与数据

配置位于 `plugins/3DCasino/config.yml`：

| 配置项 | 默认值 | 用途 |
| --- | --- | --- |
| `language` | `en_US` | `languages/` 中的语言目录，内置 `zh_CN` |
| `menu-enabled` | `true` | 启用 Dialog 菜单 |
| `rendering.mode` | `auto` | CraftEngine 启用时使用 `mixed`，否则 `vanilla`；也可明确指定 `vanilla`、`mixed`、`resource-pack` |
| `rendering.resource-pack.source` | `craftengine` | CraftEngine 统一包；也可选择 `local`、`external` |
| `rendering.resource-pack.url` | 空 | 外部托管时与当前 JAR 匹配的 ZIP 地址 |
| `rendering.resource-pack.local.bind-address` | `0.0.0.0` | 独立 HTTP 监听地址 |
| `rendering.resource-pack.local.port` | `8138` | 独立 HTTP 端口 |
| `rendering.resource-pack.local.public-url` | 空 | 可选公开地址；留空时使用玩家连接主机名 |
| `economy.enabled` | `false` | 通过 Vault 启用正金额玩法 |
| `economy.stakes.minimum`／`maximum` | `1.0`／`1000.0` | 正金额总投入范围，包含 21 点加倍 |

新的个人金额为 **0**。经济提供者可用时，玩家从机台设置选择金额。有效开局或投出弹珠前先扣款；返还包含本金，并按货币精度向下取整。关闭经济系统会把正金额偏好归零；重新开启后，玩家需要主动设置正金额。

退出、死亡、离开世界、机台卸载或重启时，未完成回合按放弃处理。已确定的收取和弹珠结果在动画结束前记录。明确被拒绝的付款会定期重试；Vault 没有幂等交易编号，结果不明的记录保留给管理员核对，不自动重复付款。服务运行时不要编辑或丢弃账本。

| `plugins/3DCasino/` 下的路径 | 内容 |
| --- | --- |
| `casino/placements.json` | 机台位置与保存的定义 |
| `casino/players/` | 个人偏好和结算摘要 |
| `casino/payments.json` | 持久化资金日记账 |
| `casino/machines/` | 可选自定义 YAML 机台定义 |
| `languages/` | 面向玩家的翻译 |
| `resource-pack/`、`resource-pack.zip` | 可编辑资源输入与生成的插件包 |

编辑生成的翻译时保留键名与 `{placeholders}`，然后运行 `/3dcasino reload`。标准中英文目录缺失的条目使用内置对应语言，其他语言回退到英文。重载成功后，已打开的赌场菜单会关闭，玩家再次打开即可看到新语言。翻译校验失败时，现有菜单和语言继续生效。

## 从集成版离线切换

先在完整备份上进行本地验证，再使用候选构建更新服务器。插件不会自动迁移数据，也没有执行线上部署。

1. 干净停服，备份世界、`plugins/3DGames/`、已有的 `plugins/3DCasino/` 以及自定义 CraftEngine 和资源目录。
2. 将 `plugins/3DGames/casino/` **完整复制**到 `plugins/3DCasino/casino/`。如果目标已有数据，先明确哪份是有效数据，不要直接覆盖。
3. 在复制的机台存档／自定义定义中，人工定向修改 `definition.models` 与 `parts` 内属于 Casino 的 `3dgames:` 自有资源引用，使其对应 `3dcasino:`。不要替换其他作者的命名空间；付款记录、金额、交易状态、UUID、所有权和坐标均保持原样。
4. 自定义 Casino CraftEngine 注册、材质／模型路径和资源包 URL 同步采用新命名空间，默认注册由各自 JAR 安装；两个插件分别使用自己的配置与资源目录。
5. 在备份副本检查机台恢复、个人偏好、未结款、两套命令、资源切换和各自占用限制，再切换服务器。保留原始数据和备份，不让两个插件同时写同一账本，不删除旧目录。
