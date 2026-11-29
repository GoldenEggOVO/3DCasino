# 3DCasino · Player guide

[Project home](../README.md) · [简体中文](playing.zh-CN.md)

## Playing a machine

Players operate buttons and controls on the machine. Sneak and right-click a machine to open its settings. Owners and administrators may remove idle machines. Each player has their own stake and preferences; a machine's placement does not assign one shared stake to everybody.

3DCasino runs independently without client mods or an extra Core plugin. CraftEngine and a resource pack are optional; Vault plus an enabled economy provider is needed only for positive stakes. Without the resource pack, machines use native Display models. Loaded resource packs provide matching machine artwork. Menus use native Dialog text buttons. The resource-pack switch is in **Settings**. On subpages, click the yellow **[Back]** link below the description to return one level. Press Esc to close the menu.

## Machines and game IDs

| Machine | Game ID | How to play |
| --- | --- | --- |
| Plinko | `plinko` | Drop balls through 12 rows. The landing slot determines the return. Several balls can animate at once. |
| Mines | `mines` | Choose the mine count before starting. Reveal safe cells to raise the return, then collect before hitting a mine. |
| Blackjack | `blackjack` | Reach 21 without going over. A is 1 or 11. Dealer stands on soft 17. Natural 21 returns 2.5×; a normal win 2×; a tie returns your stake. Double adds the same amount and draws one final card. |
| Crash | `crash` | Collect before the multiplier crashes. A collected result is retained during the remaining animation. |
| Slots | `slots` | Spin the reels. Matching symbols determine the return. |
| Duck Race | `duck_race` | Select a duck, then start the race. Your duck must win. |
| Wheel of Fortune | `wheel_of_fortune` | Spin the wheel. The marked sector decides the return; AGAIN spins once more. |
| Money Wheel | `money_wheel` | Select a number, then spin. Matching the final sector wins at its displayed multiplier. |
| Penguin Cross | `penguin_cross` | Choose a path to advance. Collect after a safe step, or continue for a larger return. |
| Keno | `keno` | Select up to 10 numbers from 1–40, then draw. More matches increase the return. |
| HiLo | `hilo` | Set a threshold and choose higher or lower before rolling. |
| Dragon Tower | `dragon_tower` | Choose one of four paths on each of six floors. Avoid the trap, then collect or climb higher. |
