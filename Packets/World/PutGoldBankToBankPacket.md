[[Packets|Packets]] / [[World|World]] / [[PutGoldBankToBankPacket|PutGoldBankToBankPacket]]
## Packet Structure
Type | Name | Summary
--- | --- | ---
byte | Flag | Gets the flag (always 0).
byte | DestinationSlot | Gets the destination slot.
byte | SourceSlot | Gets the source slot.
uint | Gold | Gets the amount of gold.
