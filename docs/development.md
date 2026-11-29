# 3DCasino · Development

[Project home](../README.md) · [简体中文](development.zh-CN.md)

```text
3DCasino/
├── src/             Java, defaults, translations, native models and tests
├── resource-pack/   Client assets, CraftEngine registrations and source artwork
├── docs/            Player, server and developer guides
├── tools/           Packaging, native-head tools and checks
├── pom.xml          Maven configuration
└── LICENSE          Code license
```

Java is under `src/main/java/GoldenEggOVO/TDCasino/`. `TDCasinoPlugin.java` wires the plugin; `game/` contains the twelve rules and machines, `machine/` owns sessions/definitions/persistence, `render/` handles geometry and audiences, `menu/` owns Dialog pages, `economy/` contains the payment journal, and `Core/platform/` isolates server-specific scheduling, messages and native dialogs. `Core/pack/` manages pack delivery, and `Core/render/` tracks viewers and display movement. `command/`, `integration/`, `interaction/` and `text/` handle their corresponding boundaries. Tests mirror this layout; no external Core service is required.

Use JDK 25, Maven 3.9+ and Python 3.12+:

```sh
mvn -B -ntp clean
python tools/package_resource_pack.py
mvn -B -ntp package
python -m unittest discover -s tools/tests -t . -p "test_*.py"
python tools/package_source.py
```

Build the pack before Maven so the JAR contains the matching ZIP and checksum. Outputs are `target/3DCasino-1.0.0.jar`, `target/3DCasino-resource-pack.zip`, its manifest and `target/3DCasino-source.zip`. Java results are in `target/surefire-reports/`. Head-artwork tools may need Pillow; runtime needs no MineSkin key. Automated tests do not establish client visual, sound or FPS acceptance.

For compatibility checks with local server builds, use `python tools/tests/server/run_compat_matrix.py --help`. The two-player resource-pack test is `tools/tests/server/pack_probe/run_pack_layers.py`. Both use temporary worlds on loopback. The model parser in `tools/tests/client/CasinoModelProbe.java` runs with the official client libraries for the version being checked.
