# Frequently Asked Questions

## General

**Q: Is AE2Enhanced compatible with standard AE2?**
Not tested, probably incompatible. Requires **AE2-UEL v0.56.7+**.

**Q: Can I use it on a server?**
Yes. Required on both client and server.

## Assembly Hub

**Q: Why can't parallel crafting be applied correctly in some cases?**
Due to the complexity of different modpacks, please open an issue and I will prioritize the fix.

**Q: Abnormal behavior when crafting near Long.MAX_VALUE?**
Limited by AE2-UEL's architecture.

**Q: Very slow calculation for catalyst-type recipes?**
Limited by AE2-UEL's architecture. Optimization will be considered later.

**Q: Duplicate-type recipes only yield half the ordered amount?**
Duplicate-type recipes are a special case of catalyst-type recipes and have not been specially adapted.

**Q: Recipes with tools cannot recognize tools as catalysts?**
This is not possible in AE2-UEL itself. Optimization will be considered later.

**Q: How do I auto-upload patterns?**
Install an **Auto-Upload Upgrade** in the hub.

## Wireless Channel

**Q: Can I connect across dimensions?**
Yes, if `crossDimension` is true in config (default).

**Q: Receiver card not working?**
Make sure:
1. The card is bound (insert into transmitter GUI first).
2. The transmitter chunk is loaded.

## Stocking Bus

**Q: Not working?**
Check:
1. Target container's I/O sides are correct.
2. Relevant storage support addon mod is installed.
3. If neither works, open an issue.

## Hyperdimensional Storage

**Q: Is there a capacity limit?**
Mathematically yes, the limit is `2^Int.MAX_VALUE approx 2^2^31`. In practice, unreachable under normal gameplay.

**Q: I need support for other storage types.**
First, this type needs an existing AE storage addon (e.g., gas - MEKEng). Then open an issue and I will consider adaptation.

**Q: Where are the files?**
`<world>/ae2enhanced/storage/`. Each multiblock corresponds to one dat file.

## Black Hole Crafting

**Q: Is there an input limit when using CraftTweaker?**
Recommended input item types <= `5`. Input quantity is not limited. You can even create a recipe combining one million cobblestones (if your computer can handle that many dropped items).

**Q: The ritual-created mini black hole is not crafting?**
The event horizon lasts 300 seconds by default, and the mini black hole needs to be right-clicked to start crafting (will complete all feasible recipes at once).

## Performance

**Q: FPS drops when opening terminal?**
Use SMALL mode instead of TALL. TALL renders more slots. Some optimizations have already been applied to the terminal.
