# Installation

## Requirements

| Component | Version |
|---|---|
| Minecraft | 1.12.2 |
| Forge | 14.23.5.2768 or later |
| AE2-UEL | v0.56.7 or later |

## Optional Dependencies

These mods unlock additional features but are not required:

| Mod | Feature Unlocked |
|---|---|
| **Mekanism** | Gas support in Universal Bus and Omni Terminal |
| **Thaumcraft** | Essentia support in Universal Bus and Omni Terminal |
| **Thaumic Energistics** | Essentia terminal compatibility |
| **Baubles** | Omni Terminal can be worn in trinket slot (Shift+E to open) |
| **HadEnoughItems (HEI)** | JEI integration for Omni Terminal recipe transfer |

## Setup

1. Install **Minecraft Forge 1.12.2**.
2. Place `ae2-uel-v0.56.7.jar` into your `mods/` folder.
3. Place `AE2Enhanced-1.4.4.jar` into your `mods/` folder.
4. (Optional) Place any optional dependency JARs into `mods/`.
5. Launch Minecraft.

## Server Installation

The mod is required on both client and server. Install the same JAR files on the server-side `mods/` folder.

## Troubleshooting

| Problem | Solution |
|---|---|
| Crash on startup with `NoClassDefFoundError` | Install AE2-UEL. AE2Enhanced will not load without it. |
| Gas/Essentia features missing | Install Mekanism / Thaumcraft. These are optional. |
| Omni Terminal GUI invisible/broken | Ensure AE2-UEL v0.56.7 is installed. Other AE2 versions will not work. |
| `IllegalAccessError` on startup | Update to AE2Enhanced 1.4.4. Earlier versions had classloading issues. |
