# 3DCasino · Resource packs

[Project home](../README.md) · [简体中文](resource-pack.zh-CN.md)

## Resource maintenance

The namespace is `3dcasino`. Default CraftEngine registrations are installed from the JAR into `plugins/CraftEngine/resources/3dcasino/`, preserving existing entries and adding missing defaults. Casino and Tabletop have separate resources; shared card artwork is self-contained in each distribution. CraftEngine delivery uses its complete unified pack and existing host.

For routine texture changes, edit the generated server `resource-pack/assets/3dcasino/` files and run `/3dcasino reload-pack`. On startup, the plugin upgrades unmodified stock models and stock pack metadata from the 26.2-only pack. Custom files retain their contents. Invalid edits retain the last usable archive. Wait for rebuild completion before another CraftEngine generation operation. Machines use native geometry until the player has loaded the pack and the models are ready. Each plugin removes only its own resource-pack request.

Local and external packs use the item models shipped in the JAR. To use them without CraftEngine, set `rendering.mode` to `mixed` or `resource-pack`. For standalone `source: local`, expose port 8138 or reverse-proxy `/3dcasino/`. For `source: external`, publish the ZIP matching the JAR and configure its URL; the checksum is bundled. Restart after changing source or listener settings.

Source assets live under `resource-pack/assets/3dcasino/`: models in `models/item/`, definitions in `items/`, and images in `textures/`. Casino-specific files use `casino/<game>/`; immutable shared cards use `shared/playing_cards/`. Default registrations are under `resource-pack/craftengine/`. `originals/`, `licenses/` and `sources.json` retain source artwork and attribution; originals are excluded from the client ZIP. Native geometry is in `src/main/resources/vanilla-models/casino/`, with its index in `vanilla-models/index.json`. Changing signed native card artwork also requires regenerating textures and compiling; ordinary pack reloads do not replace head skins.
