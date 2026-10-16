# Inventory and Container Slots

When a handled inventory or container is open, ChatCraft detects the actual Minecraft slots and renders labels such as `A1`, `B1`, and `C2` over them.

| Example | Action |
| --- | --- |
| `A1` | Left-click slot A1 |
| `RA1` | Right-click slot A1 |
| `SA1` | Shift-click slot A1 |

The labels are assigned to the visible slots in their displayed row order. Always use the labels currently shown on screen.

Labels are drawn in bright green at the top-left of every slot so they remain readable above item icons. A normal left-click can pick an item up onto Minecraft's cursor stack. While an item is picked up, it follows ChatCraft's virtual cursor; clicking another slot places or swaps it normally.

When chat clicks a slot, a virtual cursor moves to it, briefly highlights the click target, and carries any picked-up item. This cursor is visual only: ChatCraft sends the interaction through Minecraft's slot APIs and never moves the Windows cursor or uses desktop coordinates.

ChatCraft uses Minecraft's `ScreenHandler`, `Slot`, and internal slot-interaction APIs. It never relies on desktop mouse coordinates.

The generic mapper supports standard handled vanilla screens where possible, including:

- Player inventory and crafting
- Chests and barrels
- Furnaces and hoppers
- Villager trading
- Anvils and smithing tables
- Brewing stands
- Enchanting tables

