# AE2Enhanced Wiki

**AE2Enhanced** is a late-game Forge mod for **Minecraft 1.12.2** that extends **AE2 Unofficial Extended Life (AE2-UEL)** with massive multiblock structures, a powerful central automation interface, and a broad set of endgame utilities.

## Quick Links

- [Guide](Guide) - in-game guide book (hold **G** while hovering an item)
- [Blocks & Items](Blocks-and-Items) - multiblocks, interfaces, buses, devices, tools, machines
- [Personal Dimension](Personal-Dimension) - a pocket dimension for every player
- [Singularity Chamber](Singularity-Chamber) - late-game high-parallelism processing machine
- [LP Crafting Planner](Crafting-Planner) - LP-based crafting calculation
- [Display Wall](Display-Wall) - free-form network statistics wall
- [Omni Terminal](Omni-Terminal) - universal wireless terminal (currently being rewritten)
- [Integration](Integration) - mod and device compatibility
- [Commands & Config](Commands-and-Config) - every command and config option
- [Diagnostics & Performance](Diagnostics-and-Performance) - health checks, profiling and alerts
- [FAQ](FAQ)

## Overview

| Feature group | Description |
|---|---|
| **Multiblock structures** | Supercausal Assembly Hub (344 blocks, extreme parallel crafting with automatic pattern upload), Hyperdimensional Storage Nexus (21 blocks, `HugeCount` storage for items / fluids / gases / essentia, snapshot + WAL external persistence), Supercausal Computation Core (~860 blocks, a managed pool of native AE2 `CraftingCPUCluster` instances) |
| **Central ME Interface** | Remote binding, 13 supported mod device families, unlimited CPU-free one-to-many parallel dispatch, automatic product collection, Virtual Parallel Cards (Tier 1-8) |
| **Smart Pattern Interface** | Bulk conversion of JEI recipes into Smart Patterns, per-recipe enable / lock, pure manual configuration (not connected to the ME network) |
| **Buses & storage** | Universal Import / Export Bus (one bus for items, fluids, gases and essentia), Stocking Bus, Energy Storage Bus (RF) |
| **Energy & resource nodes** | Network Access Node (RF / Mana / Starlight), Chunk Power & Mana Nodes (plus compressed 3x3 variants), EMC Interface |
| **Wireless channels** | Wireless Channel Transmitter (32 dense channels) + Channel Receiver Card |
| **Tools** | Universal Memory Card, Advanced ME Omni Tool, ME Placement Tool, AE2Enhanced Guide |
| **Crafting systems** | Black Hole Crafting, Singularity Processing Chamber, Micro Singularity Ritual, Singularity Fuel |
| **Machines** | Singularity Processing Chamber, Advanced ME Collector, ME Network Recycler, Display Panel + Display Frames |
| **Personal Dimension** | Per-player pocket dimension with configurable rules, floor presets and invite-based sharing |
| **LP Crafting Planner** | LP-based crafting calculation (SCC condensation layering + three-phase lexicographic simplex); handles cyclic recipes the native calculator cannot solve |
| **Display Wall** | Free-form 2~16 x 2~9 display wall with 5 chart types |
| **Omni Terminal** | Universal wireless terminal combining item browsing, crafting and pattern encoding - **currently undergoing a complete rewrite** |

## Version

Current version: **1.7.9.0**

Hard requirements:
- **Minecraft** 1.12.2
- **Forge** 14.23.5.2768+
- **AE2-UEL** v0.56.7+
- **MixinBooter** 10.6+

Recommended for fluid / gas / essentia terminal support: [AE2FluidCraft-Rework-Unofficial](https://github.com/Circulate233/AE2FluidCraft-Rework-Unofficial) (AE2Enhanced's own fake-item based display is deprecated).

License: **GPL-3.0**.
