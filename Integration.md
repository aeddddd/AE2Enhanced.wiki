# Third-Party Integration

## Required

### AE2 Unofficial Extended Life (AE2-UEL)
- Version: **v0.56.7+**
- AE2Enhanced will not load without it. It is not compatible with standard AE2.

### MixinBooter
- Version: **10.6+**
- AE2Enhanced will not load without it.

## Recommended

### AE2FluidCraft-Rework-Unofficial (ae2fcru)
- Provides the modern unified fluid / gas / essentia terminal support.
- AE2Enhanced's **own fake-item based fluid and gas display is deprecated** - install this mod instead.

## Central ME Interface - Supported Mods and Devices

The Central ME Interface adapts automatically to the devices below. No manual player action is needed: once the target is bound and the recipe is encoded, crafting starts on its own (including the Infusion Matrix and Astral Sorcery). Returned items such as empty buckets are collected automatically.

| Mod | Supported Devices |
|---|---|
| **Blood Magic** | Alchemy Table, Soul Forge, Blood Altar |
| **Thaumcraft 6** | Infusion Matrix, Crucible |
| **Astral Sorcery** | All tiers of Starlight Altars |
| **Actually Additions** | Empowerer (with Display Stands) |
| **Extended Crafting** | Combination Crafting Core, all tiers of Crafting Tables, Quantum Compressor, Ender Crafter |
| **Avaritia** | Extreme Crafting Table |
| **Botania** | Petal Apothecary, Mana Pool, Alfheim Portal, Runic Altar, Terrestrial Agglomeration Plate |
| **Bewitchment** | Witches' Cauldron, Spinning Wheel, Distillery |
| **Draconic Evolution** | Fusion Crafting Core (with injectors) |
| **Ender IO** | All machines (namespace-wide adapter) |
| **Thermal Expansion** | All machines (namespace-wide adapter) |
| **NuclearCraft** | All machines (Legacy and Overhauled, namespace-wide adapter) |
| **Tech Reborn** | 19 machine types (Alloy Smelter, Industrial Blast Furnace, Industrial Grinder, ...) |
| **Generic fallback** | Any block exposing `IItemHandler` on any side |

## JEI / HEI (HadEnoughItems)

- Recipe transfer into AE2Enhanced machines and pattern encoding.
- Ghost ingredient dragging.
- **F-key search** (configurable key) that searches AE2 terminals from JEI/HEI.
- Recipe categories for **Black Hole Crafting** and the **Singularity Processing Chamber**.

## CraftTweaker

AE2Enhanced registers five ZenScript entry points:

```zenscript
// Black hole crafting
import mods.ae2enhanced.BlackHole;
BlackHole.addRecipe(<minecraft:obsidian>, [<minecraft:stone> * 8, <minecraft:diamond>]);
BlackHole.removeRecipe("stable_spacetime_manifold");

// Singularity Processing Chamber (timeTicks = processing time)
import mods.ae2enhanced.SingularityChamber;
SingularityChamber.addRecipe(<minecraft:obsidian> * 2, [<minecraft:stone> * 64], 100);
SingularityChamber.removeRecipe("ct_...");

// Micro singularity ritual
import mods.ae2enhanced.SingularityRitual;
SingularityRitual.addRecipe("my_ritual", [<minecraft:nether_star> * 4], <minecraft:nether_star>, <minecraft:beacon>, 1200);
SingularityRitual.removeRecipe("my_ritual");

// Singularity fuel
import mods.ae2enhanced.SingularityFuel;
SingularityFuel.addFuel("my_fuel", <minecraft:diamond>, 6000);
SingularityFuel.addPermanentFuel("my_permanent", <minecraft:nether_star>);
SingularityFuel.removeFuel("my_fuel");

// Assembly Hub custom upgrade cards (parallel and speed only)
import mods.ae2enhanced.AssemblyHub;
AssemblyHub.registerParallelUpgrade(<my_mod:quantum_parallel>, 5, [64, 2048, 65536, 2097152, 67108864]);
AssemblyHub.registerSpeedUpgrade(<my_mod:temporal_accelerator>, 5, [20, 10, 5, 2, 1]);
AssemblyHub.removeUpgrade(<my_mod:quantum_parallel>);
```

## Other Integrations

| Mod | Integration |
|---|---|
| **ProjectE** | EMC Interface; EMC balances handled at BigInteger precision |
| **Cell Terminal** (cellterminal) | Registers the EMC Interface as a storage bus scanner so its contents show up in the Cell Terminal |
| **TII** (Terminal Interaction Integration) | Registers RF / Mana / Starlight resource providers so those resources can be viewed and handled from terminals |
| **Mekanism + MekanismEnergistics** | Gas storage channel and gas support in the Universal Bus, Stocking Bus and storage system |
| **Thaumcraft + Thaumic Energistics** | Essentia storage channel and essentia support |
| **StorageDrawers / FunctionalStorageLegacy** | Drawer hash-index adapter, so drawer contents are indexed efficiently |
| **Modular Machinery CE** | Machine recipe harvesting for the diagnostics toolkit |
| **RandomComplement** | Smart-blocking compatibility to avoid over-crafting loops |
| **Botania** | Mana channel, chunk mana nodes and mana transfer |
| **Astral Sorcery** | Starlight channel and the Network Access Node's starlight IO |

## Universal Memory Card - Cross-Mod Copying

The Universal Memory Card can copy configuration and upgrade cards from machines outside AE2 as well, including:

- **Mekanism**
- **Ender IO**
- **Thermal Expansion**
- and more

## Reporting Issues

If you find a compatibility issue that is not listed here, please open a GitHub issue with:

1. Mod name and version
2. AE2Enhanced version
3. Steps to reproduce
4. Crash log (if applicable)
