# Guide Book

AE2Enhanced ships its own in-game **Markdown guide book** — it is not a Patchouli book. The guide contains **28 pages**, is available in **English and Simplified Chinese**, and can be recolored with **four themes**.

---

## Opening the Guide

- **Hover an item that has a guide page.** A *"hold G to show guide"* line appears in the item's tooltip together with a progress bar. **Hold G for 10 ticks (0.5 s)** and the corresponding page opens. Releasing G drains the bar at 2 ticks per tick.
- The guide opens on the index page when no item is hovered.

The whole guide system is client-side and can be turned off entirely with `Guide.enabled = false` — that disables page loading, the tooltip hint and the hotkey.

---

## Reading the Guide

- Browse topics in the **navigation tree** on the left; categories expand and collapse.
- Click blue cross-references to jump between pages.
- Use the **theme button** in the top bar to cycle color themes; the choice is written back to `Guide.theme`.
- Pages reload automatically on a resource reload (F3+T) or a language switch.

Content is loaded from `assets/ae2enhanced/guides/ae2enhanced/guide/`. Translated pages live under `_zh_cn/` with the same names and paths, and replace the base page when the client language is not `en_us`.

---

## Content

| Section | Pages |
|---|---|
| **Index** | Overview, how to use the guide, topic list |
| **Machines** | Supercausal Assembly Hub, Hyperdimensional Storage Nexus, Supercausal Computation Core |
| **Devices** | Central ME Interface, wireless channels, network access node, chunk nodes, collector and recycler, smart pattern, display wall |
| **Buses** | Stocking Bus, universal buses, energy storage bus |
| **Tools** | Omni Terminal, ME Omni Tool, memory card, placement tool |
| **Systems** | Personal dimension, black hole crafting, commands and config |
| **Integration** | Thaumcraft, Mekanism, Botania, ProjectE and more |
| **FAQ** | Frequently asked questions |

---

## Themes

| ID | Name |
|---|---|
| `vscode-dark` | VS Code Dark+ (default) |
| `github-light` | GitHub Light |
| `dracula` | Dracula |
| `nord` | Nord |

---

## Configuration

| Key | Default | Meaning |
|---|---|---|
| `Guide.enabled` | true | Enable the in-game guide system (page loading, hold-G hotkey, guide GUI) |
| `Guide.theme` | `vscode-dark` | Color theme: `vscode-dark`, `github-light`, `dracula` or `nord` |

---

## Related Pages

- [Home](Home)
- [Blocks & Items](Blocks-and-Items)
- [Commands and Config](Commands-and-Config)
- [FAQ](FAQ)
