# Blocks & Items

---

## Supercausal Assembly Hub

A massive 344-slot multiblock crafting array for high-throughput parallel autocrafting.

### Blocks

| Block | Function |
|---|---|
| Assembly Casing | Standard structural block |
| Assembly Inner Wall | Internal structural block |
| Assembly Controller | Multiblock controller (must be unique) |
| Assembly Stabilizer | Structure stability |
| Assembly ME Interface | ME network connection |

### Features
- **344 crafting pattern slots** at max tier.
- Each slot runs independently — hundreds of jobs simultaneously.
- **Auto-Upload Upgrade**: Patterns encoded in the Omni Terminal automatically transfer to the nearest hub.
- Supports standard AE2 upgrade cards (Speed, Capacity).

### Usage
1. Build the multiblock and connect the ME Interface to your network.
2. Insert **crafting-mode patterns** (not processing-mode).
3. Submit jobs via any terminal.

**Tip:** Keep the structure chunk-loaded. The hub must stay loaded to process jobs.

---

## Hyperdimensional Storage Nexus

Infinite-capacity storage backed by external files.

### Blocks

| Block | Function |
|---|---|
| Hyperdimensional Casing | Structural block |
| Hyperdimensional Core | Storage controller |
| Hyperdimensional Drive Bay | Expansion block |

### Features
- **Theoretical infinite capacity** (limited only by disk space).
- Each item type stored in a separate JSON file under `<world>/ae2enhanced/storage/`.
- `asyncIO` setting (default: on) writes files in the background to prevent lag.
  - Turn off for guaranteed persistence at the cost of potential lag.
- Supports priority-based storage routing like standard ME drives.
- Can store fluids, gases, and essentia when optional mods are installed.

### Usage
1. Build the multiblock and connect to your ME network.
2. Items route to the Nexus based on storage priority.
3. Files are saved automatically.

---

## Supercausal Computation Core

An upgraded crafting CPU with enhanced parallelization.

### Features
- Higher co-processor limit than standard AE2 CPUs.
- Optimized task scheduling reduces idle time.
- Automatically cleans up leaked crafting CPU entries when dismantled or unloaded.
- When paired with the Assembly Hub, intelligently balances jobs across all 344 slots.

### Usage
1. Craft and place on your ME network.
2. Add co-processor blocks to increase parallel capacity.
3. Monitor active crafting through the Omni Terminal's pinned first row.

---

## Universal Import Bus

Imports items, fluids, gases (Mekanism), and essentia (Thaumcraft) into the AE network.

### Features
- Automatic type detection based on filter contents.
- Whitelist / blacklist / import-all modes.
- Round-robin distribution across connected inventories.
- Supports AE2 upgrade cards (Speed, Capacity, Redstone).

### Usage
Place on any external container, insert filter items, and configure mode.

---

## Universal Export Bus

Exports items, fluids, gases, and essentia from the AE network to external containers.

### Features
- Same multi-type support as Import Bus.
- Scheduling modes: default, round-robin, random.
- Supports AE2 upgrade cards and redstone control.

---

## Stocking Bus

A smart bus that maintains exact target amounts in external containers.

### Crafting
```
[Universal Import Bus] [Redstone Comparator] [Universal Export Bus]
```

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

### Usage Tips
- Use with ME Interfaces or machine input buffers.
- Add Speed Cards if dealing with large inventories — the bus has a per-tick work limit.
- If a slot shows a ghost item with count 0, middle-click it and enter 0 to clear.

---

## Wireless Channel Transmitter

Enables wireless grid connections using Channel Receiver Cards.

### Blocks

| Block | Function |
|---|---|
| Wireless Channel Transmitter | Directional transmitter (back face connects to dense cable) |
| Channel Receiver Card | Upgrade card that binds to a transmitter |

### How to Use
1. Insert a blank Channel Receiver Card into the transmitter GUI. It binds automatically.
2. Take the bound card and insert it into any AE2 Part or ME Interface upgrade slot.
3. The Part now shares channels and items with the transmitter's grid.

### Configuration

| Setting | Default | Description |
|---|---|---|
| `maxRange` | 64 blocks | Max connection range |
| `crossDimension` | true | Allow cross-dimension links |
| `transmitterPower` | 4.0 AE/t | Idle power draw |
| `extraUpgradeSlots` | 2 | Bonus upgrade slots for receiver cards |

### Tips
- The transmitter only connects on the back face.
- The transmitter chunk must stay loaded.
- Cross-dimension links use more power.

---

## Universal Memory Card

An enhanced memory card that supports AE2Enhanced's custom Parts and Tiles.

### Crafting
```
[Engineering Proc] [Gold Ingot]      [Engineering Proc]
[AE2 Memory Card]  [Diamond]         [AE2 Memory Card]
[Engineering Proc] [Gold Ingot]      [Engineering Proc]
```

### Supported Targets
- Stocking Bus (target amounts, mode, filters)
- Universal Import/Export Bus (mode, round-robin index, filters)
- Wireless Channel Transmitter (auto-pulls upgrades via bound transmitter)
- All standard AE2 Parts and Tiles

### How to Use
- **Shift+right-click** a configured block to copy.
- **Right-click** a compatible block to paste.
- **Air-right-click** to open the GUI and select target type manually.

---

## Black Hole Crafting

A singularity-based crafting system for end-game recipes.

### Mechanics
1. Create a **Micro Singularity** using a Matter Condenser.
2. Place it in the ritual structure and activate.
3. An **Event Horizon** forms (lasts 30 seconds by default).
4. Items near the horizon are transformed according to Black Hole recipes.

### Recipe Types

**Singularity Consumption Recipes**
- Require an active event horizon (consumed).
- Produce high-tier outputs.
- Single-use per ritual.

**Stable Recipes**
- Require a **Stabilized Singularity** (not consumed).
- Can be repeated.

### CraftTweaker Support

```zenscript
import mods.ae2enhanced.BlackHole;

// Singularity consumption
BlackHole.addSingularityRecipe(
    <minecraft:diamond> * 64,
    <ae2enhanced:supercausal_ingot>,
    1000000
);

// Stable recipe
BlackHole.addStableRecipe(
    <minecraft:iron_block> * 16,
    <ae2enhanced:compressed_iron>,
    500000
);
```

---

## Upgrade Cards

### Standard AE2 Cards

All standard AE2 upgrade cards work in AE2Enhanced devices. Effects vary by device — see individual device pages above.

### Omni Terminal Cards

| Card | Effect |
|---|---|
| **Magnet Card** | H-key cycles OFF/Inventory/Network. 7-block range. |
| **Picker Card** | Middle-click extracts stack or opens crafting GUI. |

### Assembly Hub Cards

| Card | Effect |
|---|---|
| **Auto-Upload Card** | Receives patterns from Omni Terminal automatically |
| **Parallel Card** | Increases concurrent job limit |

### Recipes

**Magnet Card:**
```
[Iron Ingot] [Singularity]          [Iron Ingot]
[Redstone]   [Channel Receiver Card][Redstone]
[Iron Ingot] [Singularity]          [Iron Ingot]
```

**Picker Card:**
```
[Diamond]    [Logic Processor]      [Diamond]
[Eng. Proc]  [Gold Ingot]           [Eng. Proc]
[Diamond]    [Logic Processor]      [Diamond]
```

**Channel Receiver Card:**
Crafted at the Wireless Channel Transmitter by inserting a blank card.
