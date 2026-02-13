# Ultra PvP Manager

**Ultra PvP Manager** is a professional, high-performance plugin designed to manage 1v1 duels on Minecraft servers. It offers a complete solution with arenas, kits, matchmaking queues, and a highly customizable GUI system.

> **Full Documentation:** [Visit our Wiki](https://github.com/abeloskyyy/UltraPvPManager/wiki)

---

## Features

- **Advanced Arena System:**
  - Create, edit, and delete arenas easily.
  - Multi-arena support with dynamic selector menus.
  - Define custom spawn points and display icons.
  - Automatic region reset (Block Tracking).

- **Kit Management:**
  - Create kits directly from your inventory.
  - Fully customizable kit menus.
  - Permission-based kit access.

- **Matchmaking & Queues:**
  - Automated queuing system.
  - Smart matchmaking logic.
  - Customizable countdowns, sounds, and titles.

- **Professional GUI:**
  - Beautiful, animated menus for setup and player interaction.
  - 100% customizable layout via `config.yml`.

- **Admin Tools:**
  - Setup Wizard with wands for region defining.
  - Admin commands to manage every aspect of the plugin.
  - Reload configuration without restarting.

---

## Installation

1. Download the `.jar` file.
2. Place it in your server's `plugins/` folder.
3. Install **WorldEdit** and **WorldGuard** (Recommended for region protection).
4. Restart your server.
5. Use `/ultrapvpmanager` to verify installation.

---

## Commands Summary

### Player Commands (`/1v1`)
| Command | Alias | Description | Permission |
| :--- | :--- | :--- | :--- |
| `/1v1` | `pvp`, `duel` | Opens the Main Menu. | `ultrapvp.use` |
| `/1v1 invite <player>` | | Invite a player to a duel. | `ultrapvp.invite` |
| `/1v1 forfeit` | `ff`, `surrender` | Surrender the current match. | `ultrapvp.forfeit` |

### Admin Commands
**Main Command:** `/ultrapvpmanager` (Alias: `/upvp`)
| Command | Description | Permission |
| :--- | :--- | :--- |
| `/upvp reload` | Reloads all configuration files. | `ultrapvp.admin.reload` |
| `/upvp version` | Displays plugin version info. | `ultrapvp.admin` |
| `/upvp menu` | Opens an in-game menu for arena and kit creation, configuration, and more. | `ultrapvp.admin.menu` |

**Arena & Kit Management:** `/1v1` (Admin usage)
| Command | Description | Permission |
| :--- | :--- | :--- |
| `/1v1 createarena <name>` | Creates a new arena. | `ultrapvp.admin.arena` |
| `/1v1 arena <name> define` | Gives the wand to set arena boundaries. | `ultrapvp.admin.arena` |
| `/1v1 arena <name> setspawn<1/2>` | Sets spawn points for players. | `ultrapvp.admin.arena` |
| `/1v1 arena <name> seticon` | Sets the arena icon to the item in your hand. | `ultrapvp.admin.arena` |
| `/1v1 createkit <name>` | Creates a kit. | `ultrapvp.admin.kit` |
| `/1v1 kit <name> set` | Saves your current inventory as the kit. | `ultrapvp.admin.kit` |
| `/1v1 kit <name> give` | Gives you the selected kit. | `ultrapvp.admin.kit` |
| `/1v1 lobby set` | Sets the main lobby spawn. | `ultrapvp.admin.lobby` |

---

## Permissions

| Permission Node | Description | Default |
| :--- | :--- | :--- |
| `ultrapvp.use` | Basic access to the plugin features. | True |
| `ultrapvp.admin` | Full administrator access (master node). | OP |
| `ultrapvp.admin.arena` | Manage arenas (create/delete/setup). | OP |
| `ultrapvp.admin.kit` | Manage kits (create/delete/setup). | OP |
| `ultrapvp.invite` | Ability to send duel invites. | True |

---

## Configuration

The `config.yml` file allows you to modify almost everything:
- **Messages & Language:** Translate every message.
- **GUI Layout:** Change item names, lores, slots, and materials.
- **Rules:** Set kill rewards, match limits, and more.

*Check the `config.yml` file for detailed comments on each setting.*
