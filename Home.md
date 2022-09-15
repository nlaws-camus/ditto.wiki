# Summary of changes in this fork
Changes in nlaws-wip branch

# CYME Reader
## bug fixes
- parse TRANSFORMER SETTING taps correctly
- regulator nominal voltages were not scaled correctly
- was setting all SOURCE EQUIVALENT nodes to the source bus (in other words was only handling a single feeder)
   - can now handle a substation with feeder(s) [needs validation with multiple feeders]

## improvements
- improved logging, debug messages, doc strings, comments
- handle load power factor <= 0
- add parser for TRANSFORMER BYPHASE SETTING
- add `Winding.base_voltage` field to distinguish the basis for per-unit calculations from actual voltage settings on transformers

# OpenDSS Writer
## bug fixes
- PV `kvarlimit` -> `kvarmax` (name change in openDSS)
- replace all special characters with underscore in object names written to .dss files (openDSS does not allow special characters in object names)
-add PowerSource nominal voltage to Voltagebases

## improvements
- improved logging, debug messages, doc strings, comments
- add `Winding.base_voltage` to list of `Voltagebases`