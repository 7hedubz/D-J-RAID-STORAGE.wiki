# COLLECTOR

*Compact On-demand Liquid Lifting Equipment for Collection, Transfer, Output, and Redistribution.*

*The cauldron was never full, what do you mean?*

Pulls an empty bucket from RAID, empties a connected cauldron into it, and puts the filled bucket back. Checks that the filled bucket will fit **before** taking the empty one.

## Faces

- **Front:** connected / disconnected / error
- **Left:** cauldron pipes (data cables to any number of cauldrons)
- **Right:** RAID in
- **Bottom / back:** blank

## Errors (while On)

- No RAID
- No cauldron on the left
- RAID full
- A cauldron has liquid but RAID has no empty bucket

Empty buckets use the normal stack cost (16 for the first, +1 each extra). Filled buckets (and any other item that only stacks to 1) cost **16 bytes each**.
