# AUTO-CRAFTER

*Automated Universal Terminal for Outputting Crafted Resources Automatically, Fulfilling Technological Engineering Requests.*

*It crafts. Automatically.*

A 3×3 grid on the **top** remembers a crafting recipe. Ingredients come from RAID. The result leaves the **left** face.

## Faces

- **Front:** connected / disconnected / error
- **Right:** RAID in (data cable)
- **Left:** item output
- **Back / bottom:** blank
- **Top:** crafting grid

## GUI

Right-click opens a crafting menu. The On/Off button starts auto-crafting. Opening and closing the GUI plays the machine on/off sound; the switch itself is silent.

- Right-click a top cell while holding an item to remember that item (the item is not consumed).
- Empty-hand right-click a cell to clear it.
- Missing stock shows a darker ghost of the remembered item.

No valid vanilla crafting recipe → error face and *No valid crafting recipe.*

On with no RAID, or RAID full → error face.

## Flow

Hoppers feed RAID. The AUTO-CRAFTER only pulls from the Chassis over its right-hand cable. It does not take ingredients from your hand.

## Crafting

Shaped: polished granite around a vanilla crafter, Quartz CHEST bottom-middle.

```
G G G
G C G
G Q G
```
