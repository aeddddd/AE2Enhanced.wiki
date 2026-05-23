# Omni Terminal

The **Omni Terminal** is an advanced wireless terminal with an 18-column item grid, built-in crafting, pattern encoding, and upgrade card support.

## Crafting

```
[Dense Energy Cell] [Wireless Receiver] [Dense Energy Cell]
[Engineering Proc]  [ME Terminal]       [Engineering Proc]
[Dense Energy Cell] [Singularity]       [Dense Energy Cell]
```

## Item Grid

- **18 columns** wide (standard ME Terminal is 9).
- **SMALL** mode: 5 rows (90 slots visible).
- **TALL** mode: adapts to screen height for maximum visibility.
- Active crafting jobs are pinned to the **first row** with a colored progress border.

The first row updates every second and shows:
- Item being crafted
- Progress bar (orange → green)
- Pulse speed increases as completion nears

Completed crafting items stay visible until you close the terminal.

## Crafting Grid

- Standard 3×3 grid.
- Supports AE2 network autocrafting.
- **JEI integration**: click a JEI recipe to auto-fill the grid.
  - Default click: transfer to crafting grid.
  - **Shift+click**: transfer with quantity popup.
  - **Alt+click**: transfer to pattern encoding area.

## Pattern Encoding

Toggle between two modes:

### Crafting Mode
- 9 input slots (standard crafting layout).
- Encodes crafting patterns for the Assembly Hub.

### Processing Mode
- **81 input slots** — breaks the standard 16-input limit.
- **27 output slots** — breaks the standard 6-output limit.
- Supports substitute-enabled patterns.

**Pattern Reload:** Place an already-encoded pattern into the **output slot** to auto-load its contents back into the grid. Useful for editing existing patterns.

## Right-side Storage

- **36 high-capacity slots** with stack size up to `Integer.MAX_VALUE` (configurable).
- Data is saved to the world file, not the item itself — you will not lose stored items if the terminal is destroyed.

## Upgrade Slots

The Omni Terminal has **9 upgrade slots**.

### Standard AE2 Cards

| Card | Effect in Omni Terminal |
|---|---|
| **Speed Card** | Reduces wireless power consumption |
| **Capacity Card** | Adds 4 storage slots per card (max 36) |
| **Redstone Card** | Enables redstone-controlled activation |
| **Fuzzy Card** | Enables fuzzy search |
| **Inverter Card** | Inverts filter behavior |
| **Crafting Card** | Craft directly from JEI without opening terminal |
| **Channel Receiver Card** | Used with Wireless Channel Transmitter system |

### Omni-Specific Cards

**Magnet Card (Advanced Magnet Card)**
- Press **H** to cycle modes:
  - **OFF**
  - **Inventory** — Teleports nearby drops (7 blocks) into your inventory
  - **Network** — Inserts nearby drops into the AE network
- Scans every 5 ticks. Overflow drops appear at your feet if the target is full.
- Recipe: Iron Ingot + Singularity + Channel Receiver Card

**Picker Card (Picker Interaction Card)**
- **Middle-click** an item in the ME grid:
  - If in stock: extracts a full stack to your inventory
  - If out of stock but craftable: opens the crafting amount GUI
- Recipe: Diamond + Logic Processor + Engineering Processor

## Search & JEI

- Search box syncs with JEI.
- Press **F** (configurable) to copy JEI search query into the terminal.
- JEI bookmarks render over the terminal GUI.

## Wireless Connection

- Power drain formula: `base + distance × 0.5` AE/t
  - `base` = 1.0 AE/t (configurable)
- The terminal closes automatically if you go out of range or the network runs out of power.
- **Baubles support**: Equip in a trinket slot and press **Shift+E** to open from anywhere.

## GUI Layout

```
+--------------------------------------------------+
| [Search]                    [Mode] [Craft/Proc] ×|
|--------------------------------------------------|
| [Active Crafting Row - pinned, colored border]   |
|--------------------------------------------------|
| [ME Item Grid - 18 cols × N rows]                |
|                                                  |
|--------------------------------------------------|
| [Crafting / Pattern Area]  | [Storage 36 slots]  |
| [9 or 81 inputs]           |                     |
| [1 blank | 1 output]       |                     |
|--------------------------------------------------|
| [Player Inventory]          [Upgrade Slots × 9]  |
+--------------------------------------------------+
```

## Tips

- Use **TALL** mode on large monitors.
- **Alt+click** a JEI recipe to send it directly to pattern encoding — great for bulk pattern creation.
- If the terminal closes unexpectedly, check your wireless access point range and power.
- `SEARCH_MODE` and `TERMINAL_STYLE` are global AE2 settings, not per-terminal. Change them in the AE2 config if they seem to reset.
