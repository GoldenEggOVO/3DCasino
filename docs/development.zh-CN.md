# 3DCasino · 开发指南

[返回项目首页](../README.zh-CN.md) · [English](development.md)

```text
3DCasino/
├── src/             Java、默认配置、翻译、原版模型与测试
├── resource-pack/   客户端素材、CraftEngine 注册与原稿
├── docs/            玩家、服主和开发文档
├── tools/           打包、头颅素材工具与检查
├── pom.xml          Maven 配置
└── LICENSE          代码许可
```

Java 源码位于 `src/main/java/GoldenEggOVO/TDCasino/`。`TDCasinoPlugin.java` 装配插件；`game/` 包含十二种规则与机台，`machine/` 管理占用、定义与持久化，`render/` 管几何与显示，`menu/` 管 Dialog 页面，`economy/` 管付款日记账，`Core/platform/` 处理不同服务端的任务调度、消息与 Dialog，`Core/pack/` 管理资源包交付，`Core/render/` 维护玩家可见范围和实体移动。`command/`、`integration/`、`interaction/`、`text/` 各自负责对应边界。测试沿用相同目录，不依赖外部 Core 服务。

需要 JDK 25、Maven 3.9+、Python 3.12+：

```sh
mvn -B -ntp clean
python tools/package_resource_pack.py
mvn -B -ntp package
python -m unittest discover -s tools/tests -t . -p "test_*.py"
python tools/package_source.py
```

先打资源包再运行 Maven，使 JAR 包含匹配 ZIP 与摘要。产物为 `target/3DCasino-1.0.0.jar`、`target/3DCasino-resource-pack.zip`、资源清单和 `target/3DCasino-source.zip`；Java 报告在 `target/surefire-reports/`。头颅图案工具可能需要 Pillow，运行时不需要 MineSkin 密钥。自动检查不代表客户端画面、听感或 FPS 已验收。

准备好本地服务端构建后，运行 `python tools/tests/server/run_compat_matrix.py --help` 查看跨平台检查用法。双玩家资源包测试位于 `tools/tests/server/pack_probe/run_pack_layers.py`。两者均在本机回环地址使用临时世界。模型检查工具 `tools/tests/client/CasinoModelProbe.java` 使用待测版本的官方客户端库读取模型。
