
# Oddities

> Note: This module is an Addon, and is not included with base Quark.
  
> If you want these features, you can install it separately, just like you would Quark.

## Backpack

_1.15+_

Should you find yourself slaying a Ravager in a raid, you'll get a rare drop of Ravager Hide. The Ravager will always drop one, but may drop more depending on your level of Looting.

This Backpack can be worn in the Chest slot, and it'll give you a bunch of extra slots in your inventory to store all your stuff. Note that the backpack does not provide any protection, nor is it enchantable. Ravager Hide is extremely resistant, though, so it'll never break!

Beware however, if your backpack has items in it, you can't unequip it, and if you die with it, all the items will scatter. You may also dye the backpack just like any other leather armor.


## Crate

_1.16.4+_

The Crate is an alternative storage block that can hold up to 640 items, regardless of stack size. A full stack of an item will take up 64, but 64 different items will also take up the same amount.

This makes the crate not very good for storing bulk items, but excellent for storing a high variety of items in one spot, or for collecting unstackables.

## Magnets

_1.15+ _

Magnets are new technical blocks that can move metallic blocks. A metallic block is defined as block made of Iron Ingots, or made of things made of Iron Ingots. When powered, the front (red) side of the Magnet will push blocks forward like a piston, whereas the back side will pull blocks towards it.

When multiple Magnets are exerting force upon the same block, the one with the biggest force wins. A magnet's force upon a block is the redstone level applied to it, minus the distance.

### Blocks with Custom Behaviours
- When a Hopper is moved, it'll drop one of its items directly in front of it. If this item is a seed, it'll plant it either directly in front or one block down.
- When a Stonecutter is moved, it'll break any block that's above it. Very hard blocks such as Obsidian can't be broken like this.
- When a Cauldron is moved, the items inside will move with it. (This isn't really a custom behaviour, because any concave block will do this, but it was worth noting)

## Matrix Enchanting

_1.15+_

Matrix Enchanting is a complete overhaul of the enchanting system. Pieces can be generated using lapis and XP. The pieces then have to be laid on the grid to enchant the item. Pieces can be rotated and upgraded into higher levels.

Furthermore, the enchanting table can now hold Lapis and the item you put in. The item will even render in the world! You can enchant underwater too.

### Basic Points
- Lapis can be placed in the the bottom-left slot. The lapis is stored as a "charge" meter, which you can see in the left blue bar.
- You can press the + button to generate new pieces. Each piece will contain an enchantment.
- The pieces you generate will land in the docket, the rightmost side bar.
- You can pick pieces from the docket and put them in the grid. Pieces put in the grid will affect the output enchantment.
- You can rotate pieces by right clicking.
- Generated pieces always come at enchantment level 1. To upgrade a piece you placed down in the grid, simply grab one with the same enchantment and click it on top of the placed one.

### Tips
- Incompatible pieces can never be generated - if you see a Fortune piece, you'll never see Silk Touch in that session.
- The item you're enchanting will retain its pending enchantments if you take it out.
- If candles (from the Building module) are enabled, you can use those to manipulate what type of enchantments you'd like to get. Placing down up to 4 candles of a single type will enhance the chance you'll find a given enchantment.

#### Candle Influences
- White: Unbreaking
- Orange: Fire Protection
- Magenta: Knockback, Punch
- Light Blue: Feather Falling
- Yellow: Looting, Fortune, Luck of the Sea
- Lime: Blast Protection
- Pink: Silk Touch, Channeling
- Gray: Bane of Arthropods
- Light Gray: Protection
- Cyan: Respiration, Loyalty, Infinity
- Purple: Sweeping Edge, Multishot
- Blue: Efficiency, Sharpness, Lure, Power, Impaling, Quick Charge
- Brown: Aqua Affinity, Depth Strider, Riptide
- Green: Thorns, Piercing
- Red: Fire Aspect, Flame
- Black: Smite, Projectile Protection

## Pipes

_1.15+_

Item Pipes are crafted using some Iron and Glass. As you would expect, they transport items from point A to point B. To get items into a pipe simply use a Hopper, Dropper, or any other insertion means you may have handy.

Item Pipes are rudimentary and don't include any filtering or pathing for items. The way items flow in pipes is based in a small set of rules.

If you want to know more about how Item Pipes work and how the items flow in them, press More Info.

### Pathing Rules
Apply the following rules, in order, to determine where an item will go when in a pipe:

Items will move down if possible:

Items will move forward if possible:

At an intersection, items will randomly flow left or right:

Items will not go upwards unless that's the only possibility:

Items attempting to enter a full container will bounce back (1.16+ only: Items bouncing back from pipes remember which direction they came into the pipe, and will avoid that direction):

Items will not flow into disabled (powered) pipes:

Items will fall out of pipes with momentum and enter pipes with open ends:

### Other Tips
- Comparators can read how many items are in a pipe:
- A pipe with 15 or more items inside at once will break:
- If you connect walls to pipes, you'll get a structural tidbit:

## Totem of Holding

_1.15+_

When a player dies, a Totem of Holding will spawn at the dead player's position. This totem will float around in the air, holding the player's items. Any player can retrieve the items the totem is holding by punching it a few times. (The totem won't spawn for PVP kills)

Do note that if the player who spawned the totem dies again, the totem will break and drop all of the items on the ground, like a normal death. The totem isn't an item - it just shows up for you.

A player's totem can be located by crafting a Soul Compass, which is done using a Compass and a Soul Bead (from Wraiths, in the Mobs category; replace with an Ender Pearl if Wraiths are disabled).