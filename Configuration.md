# Configuration

Config file: `config/ae2enhanced.cfg`

Most changes require a game restart. Some can be reloaded with `/ae2enhanced reload` if available.

## General

| Option | Default | Range | Description |
|---|---|---|---|
| `maxParallel` | 16 | 1+ | Max parallel jobs for Assembly Hub |
| `maxActiveOrders` | 64 | 1+ | Max concurrent crafting orders per Computation Core |

## Wireless Channel

| Option | Default | Description |
|---|---|---|
| `maxRange` | 64 | Connection range in blocks |
| `crossDimension` | true | Allow cross-dimension links |
| `transmitterPower` | 4.0 AE/t | Idle power draw |
| `extraUpgradeSlots` | 2 | Bonus upgrade slots for receiver cards |

## Hyperdimensional Storage

| Option | Default | Description |
|---|---|---|
| `storageFilePath` | `ae2enhanced/storage/` | Where storage files are saved |
| `asyncIO` | true | Background file writes. Disable for guaranteed persistence (may cause lag). |

## Omni Terminal

| Option | Default | Description |
|---|---|---|
| `defaultRows` | SMALL | SMALL (5 rows) or TALL (adaptive) |
| `magnetRange` | 7 | Magnet absorption range in blocks |
| `magnetTickRate` | 5 | Scan interval in ticks (lower = faster, more lag) |
| `wirelessPowerBase` | 1.0 | Base power drain (AE/t) |
| `wirelessPowerDistanceMultiplier` | 0.5 | Extra drain per block of distance (AE/t) |

**Power formula:** `total = base + distance × multiplier`

Example at 10 blocks: `1.0 + 10 × 0.5 = 6.0 AE/t`

## Black Hole Crafting

| Option | Default | Description |
|---|---|---|
| `ritualEnergyCost` | 1,000,000 | Energy to start a ritual |
| `eventHorizonDuration` | 600 ticks | How long the event horizon lasts (30 seconds) |

## Client

| Option | Default | Description |
|---|---|---|
| `jeiSearchKey` | F | Sync JEI search to terminal |
| `toggleMagnetKey` | H | Cycle magnet mode |
| `omniTerminalOpenKey` | Shift+E | Open terminal from anywhere (Baubles required) |
| `craftingPinColorEnabled` | true | Color-coded crafting progress borders |
| `activeCraftingRow` | true | Show pinned active crafting row |

**Note:** If `jeiSearchKey` (F) conflicts with another mod, change it in Options → Controls → Key Binds.
