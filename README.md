# Outfitter

Outfitter saves your gear sets as outfits and switches between them. Built for the 1.12.1 client.

## Changes in this fork

- Fixes the error `Outfitter.lua: attempt to concatenate local 'pSlotName' (a nil value)` when you click a bag slot, or another slot Outfitter does not track.

## What it does

- Switches outfits from a menu, a key or a command.
- Shows your current outfits in a small display. Turn it on in the options.
- Wears a Trash or Boss outfit based on the level of your target.
- Wears BeastTrash, UndeadTrash, DemonTrash and Critter outfits based on the creature type. These go on after the Trash outfit.

## Commands

| Command | What it does |
|---|---|
| `/outfitter` | List the outfit commands |
| `/outfitter wear <outfit>` | Wear an outfit |
| `/outfitter unwear <outfit>` | Take an outfit off |
| `/outfitter toggle <outfit>` | Wear an outfit, or take it off |

## Good to know

- Set keys for 10 outfits under Key Bindings, Outfitter.

## Credits

- Original addon by John Stephen
- Trash, Boss and creature type outfits, and the small display: [pepopo978](https://github.com/pepopo978)
