# Omni Terminal

The **Omni Terminal** is an advanced wireless terminal with an 18-column item grid, built-in crafting, pattern encoding, and upgrade card support.

## Item Grid

- **18 columns** wide (standard ME Terminal is 9).
- **SMALL** mode: 5 rows (90 slots visible).
- **TALL** mode: adapts to screen height for maximum visibility.
- Active crafting items can be pinned to the **first row** with a colored progress border, same as high-version AE2.

## Crafting Grid

- Standard 3x3 grid.
- Supports AE2 network autocrafting.
- **JEI integration**: click a JEI recipe to auto-fill the grid.
  - Default click: transfer to crafting grid.
  - **Shift+click**: transfer with quantity popup.
  - **Alt+click**: transfer to pattern encoding area.

## Pattern Encoding

Two modes:

### Crafting Mode
- 9 input slots (standard crafting layout).
- Encodes crafting patterns for the Assembly Hub.

### Processing Mode
- **81 input slots**
- **27 output slots**

## Upgrade Slots

The Omni Terminal has **9 upgrade slots**.

### Omni-Specific Cards

**Magnet Card (Advanced Magnet Card)**
- Press **H** to cycle modes:
  - **OFF**
  - **Inventory** - Teleports nearby drops (7 blocks) into your inventory
  - **Network** - Inserts nearby drops into the AE network
- Scans every 5 ticks. Overflow drops appear at your feet if the target is full.

**Picker Card (Picker Interaction Card)**
- **Middle-click** an item in the ME grid:
  - If in stock: extracts a full stack to your inventory
  - If out of stock but craftable: opens the crafting amount GUI

## Search & JEI

- Search box syncs with JEI.
- Press **F** (configurable) to copy JEI search query into the terminal.
