[[Packets|Packets]] / [[World|World]] / [[SelectPlayerGuildCombatPacket|SelectPlayerGuildCombatPacket]]
## Packet Structure
Type | Name | Summary
--- | --- | ---
bool | Window | Gets the window.
uint? | DefenderId | Gets the defender id.
int? | Size | Gets the SelectPlayer size.
Nullable`1[]<int, long, int, object, bool, bool, bool> | SelectPlayer | Gets the players to select.
