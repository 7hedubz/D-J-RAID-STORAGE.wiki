# LOOKER

*Logical Observation and Output Kontrol Engine for Redstone.*

*An observer with opinions and a quota.*

Watches **only the left**. When Current Count hits Count Threshold it **resets the count**, shows the pulse faces, and outputs **15 from the right for exactly 2 ticks**.

## Faces

- **Front 0001:** standby. **0002:** blink, once every 4–5 seconds.
- **Front 0003:** on detect, ¼ second, then **0004** ¼ second, then standby. Not played when the threshold fires.
- **Front 0005:** on pulse, ¼ second, then **0006**. Right **0013** only for the 2-tick redstone pulse.
- **Front 0007–0008:** error (current above threshold).
- **Left 0010:** watch face (observer-style).
- **Right 0012:** idle. **0013:** only while the 2-tick pulse is on.
- **Top 0009.**
- **Back and bottom 0011.** No emissive.

## GUI

- **On/Off** — running. Off resets the count.
- **Current Count** — `+` / `-`, number to the right of `+`.
- **Count Threshold** — pulse when current reaches this, then current resets.
- **Updates per Increment** — left-side block changes before current goes up by 1.

Does **not** connect to RAID.

## Crafting

Bamboo around an observer, Quartz CHEST bottom-middle.
