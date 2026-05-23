# Blocks & Items

---

## Supercausal Assembly Hub

Multiblock crafting array for high-throughput parallel autocrafting.

### Features
- Up to **2880 crafting pattern slots** when fully upgraded.
- Each slot runs independently - hundreds of jobs simultaneously.
- **Auto-Upload Upgrade**: Patterns encoded in the Omni Terminal automatically transfer to the nearest hub.
- Supports special upgrade cards.

---

## Hyperdimensional Storage Nexus

Infinite-capacity storage backed by external files.

### Features
- **Theoretical infinite capacity** (limited only by disk space).
- Each item type stored in a separate dat file under `<world>/ae2enhanced/storage/`.
- Can store fluids, gases, and essentia when optional mods are installed.

---

## Supercausal Computation Core

Super crafting CPU multiblock with enhanced parallelization.

### Features
- Supports `Long.MAX_VALUE` crafting storage limit.
- Auto-splitting: always maintains available CPUs.

---

## Universal Import Bus

Imports items, fluids, gases (Mekanism), and essentia (Thaumcraft) into the AE network.

## Universal Export Bus

Exports items, fluids, gases, and essentia from the AE network to external containers.

## Stocking Bus

Smart bus that maintains exact target amounts in external containers.

### Features
- Up to **9 filter slots**, each with an independent target amount.
- **Smart balancing**:
  - Below target: exports from network.
  - Above target: imports excess back to network.
- Middle-click a config slot to set the amount (supports math expressions like `64*2`).
- Target amounts use 1:1 mapping:
  - Items = item count
  - Fluids = mB
  - Gases = units
  - Essentia = units

---

## Wireless Channel Transmitter

Wireless grid connections via Channel Receiver Cards.

### How to Use
1. Insert a blank Channel Receiver Card into the transmitter GUI. It binds automatically.
2. Take the bound card and insert it into any AE2 Part or ME Interface upgrade slot.
3. The Part now shares channels with the transmitter's grid.

---

## Universal Memory Card

A stronger memory card to make your factory thrive!

### Modes
- **Copy (shift+right-click)**: Copy a block entity's configuration and upgrades.
- **Paste (right-click)**: Paste copied content (place into Wireless Channel Transmitter to pull upgrades from AE network).
- **Select (ctrl+right-click)**: Batch select similar block entities, supports batch paste.

### Currently Supported Machines
- AE2 vanilla block devices

### Future Support Targets
- AE2fc devices
- Mekanism machines
- Thermal machines
- Ender IO machines
- *Open an issue to tell me what compatibility you need*

---

## Black Hole Crafting

Singularity-based end-game crafting system.

### Mechanics
1. Create a **Micro Singularity** through a specific ritual.
2. An **Event Horizon** forms (lasts 300 seconds by default).
3. Right-click the micro singularity to execute Black Hole recipes.
4. After completing the Assembly Hub, stable black holes can be used for crafting.

### CraftTweaker Support

```zenscript
import mods.ae2enhanced.BlackHole;
BlackHole.addRecipe(IItemStack output, IItemStack[] inputs);
// Example
BlackHole.addRecipe(<minecraft:obsidian>, [<minecraft:stone> * 8, <minecraft:diamond>]);
BlackHole.removeRecipe("test_obsidian");
```

Built-in recipe names:
```
id: "test_obsidian"
id: "stable_spacetime_manifold"
id: "differential_form_stabilizer"
id: "conformal_invariant_charge"
```
