# World packets

| Packet id | Description |
| --------- | ----------- |
| [ActMsgPacket](#actmsgpacket) | Defines the ActMsgPacket structure. |
| [AddTaskbarAppletPacket](#addtaskbarappletpacket) | (Empty) |
| [AddTaskbarItemPacket](#addtaskbaritempacket) | (Empty) |
| [AwakeningPacket](#awakeningpacket) | Defines the AwakeningPacket structure. |
| [BlessednessCancelPacket](#blessednesscancelpacket) | Defines the BlessednessCancelPacket structure. |
| [BuyChipItemPacket](#buychipitempacket) | Defines the BuyChipItemPacket structure. |
| [BuyItemPacket](#buyitempacket) | (Empty) |
| [ChangeBankPasswordPacket](#changebankpasswordpacket) | Defines the ChangeBankPasswordPacket structure. |
| [ChangeFacePacket](#changefacepacket) | Defines the ChangeFacePacket structure. |
| [ChangeJobPacket](#changejobpacket) | Defines the ChangeJobPacket structure. |
| [ChatPacket](#chatpacket) | Defines the ChatPacket structure. |
| [CloseBankWindowPacket](#closebankwindowpacket) | Defines the CloseBankWindowPacket structure. |
| [CloseGuildBankWindow](#closeguildbankwindow) | Defines the CloseGuildBankWindow structure. |
| [CloseShopWindowPacket](#closeshopwindowpacket) | Defines the CloseShopWindowPacket structure. |
| [ConfirmBankPacket](#confirmbankpacket) | Defines the ConfirmBankPacket structure. |
| [CorrReqPacket](#corrreqpacket) | Defines the CorrReqPacket structure. |
| [DialogPacket](#dialogpacket) | (Empty) |
| [DoUseItemPacket](#douseitempacket) | Describes the packet structure of the DOUSEITEM. |
| [DoUseItemTargetPacket](#douseitemtargetpacket) | Defines the DoUseItemTargetPacket structure. |
| [DropGoldPacket](#dropgoldpacket) | Defines the DropGoldPacket structure. |
| [DropItemPacket](#dropitempacket) | Defines the DropItemPacket structure. |
| [DuelNoPacket](#duelnopacket) | Defines the DuelNoPacket structure. |
| [DuelRequestPacket](#duelrequestpacket) | Defines the DuelRequestPacket structure. |
| [DuelYesPacket](#duelyespacket) | Defines the DuelYesPacket structure. |
| [EquipItemPacket](#equipitempacket) | (Empty) |
| [ErrorPacket](#errorpacket) | Defines the ErrorPacket structure. |
| [ExpBoxInfoPacket](#expboxinfopacket) | Defines the ExpBoxInfoPacket structure. |
| [ExperiencePacket](#experiencepacket) | Defines the ExperiencePacket structure. |
| [FocusObjectPacket](#focusobjectpacket) | Defines the FocusObjectPacket structure. |
| [GetClockPacket](#getclockpacket) | Defines the GetClockPacket structure. |
| [GetGoldBankPacket](#getgoldbankpacket) | Defines the GetGoldBankPacket structure. |
| [GetItemBankPacket](#getitembankpacket) | Defines the GetItemBankPacket structure. |
| [GetItemGuildBankPacket](#getitemguildbankpacket) | Defines the GetItemGuildBankPacket structure. |
| [GetItemGuildCombatPacket](#getitemguildcombatpacket) | Defines the GetItemGuildCombatPacket structure. |
| [GetPenyaGuildGuildCombatPacket](#getpenyaguildguildcombatpacket) | Defines the GetPenyaGuildGuildCombatPacket structure. |
| [GetPenyaPlayerGuildCombatPacket](#getpenyaplayerguildcombatpacket) | Defines the GetPenyaPlayerGuildCombatPacket structure. |
| [IncJobLevelPacket](#incjoblevelpacket) | Defines the IncJobLevelPacket structure. |
| [IncStatLevelPacket](#incstatlevelpacket) | Defines the IncStatLevelPacket structure. |
| [InGuildCombatPacket](#inguildcombatpacket) | Defines the InGuildCombatPacket structure. |
| [JoinGuildCombatPacket](#joinguildcombatpacket) | Defines the JoinGuildCombatPacket structure. |
| [JoinPacket](#joinpacket) | Defines the JoinPacket structure. |
| [KeepAlivePacket](#keepalivepacket) | Defines the KeepAlivePacket structure. |
| [LocalPosFromIAPacket](#localposfromiapacket) | Defines the LocalPosFromIAPacket structure. |
| [MagicAttackPacket](#magicattackpacket) | Defines the MagicAttackPacket structure. |
| [MeleeAttack2Packet](#meleeattack2packet) | Defines the MeleeAttack2Packet structure. |
| [MeleeAttackPacket](#meleeattackpacket) | Defines the MeleeAttackPacket structure. |
| [ModifyStatusPacket](#modifystatuspacket) | (Empty) |
| [MoveBankItemPacket](#movebankitempacket) | Defines the MoveBankItemPacket structure. |
| [MoveItemPacket](#moveitempacket) | Defines the MoveItemPacket structure. |
| [MoverFocusPacket](#moverfocuspacket) | Defines the MoverFocusPacket structure. |
| [OpenBankWindowPacket](#openbankwindowpacket) | Defines the OpenBankWindowPacket structure. |
| [OpenGuildBankWindow](#openguildbankwindow) | Defines the OpenGuildBankWindow structure. |
| [OpenShopWindowPacket](#openshopwindowpacket) | Defines the OpenShopWindowPacket packet structure. |
| [OutGuildCombatPacket](#outguildcombatpacket) | Defines the OutGuildCombatPacket structure. |
| [PartyAddMemberPacket](#partyaddmemberpacket) | Defines the PartyAddMemberPacket structure. |
| [PartyChangeExperienceModePacket](#partychangeexperiencemodepacket) | Defines the PartyChangeExperienceModePacket structure. |
| [PartyChangeItemModePacket](#partychangeitemmodepacket) | Defines the PartyChangeItemModePacket structure. |
| [PartyChangeLeaderPacket](#partychangeleaderpacket) | Defines the PartyChangeLeaderPacket structure. |
| [PartyChangeNamePacket](#partychangenamepacket) | Defines the PartyChangeNamePacket structure. |
| [PartyChangeTroupPacket](#partychangetrouppacket) | Defines the PartyChangeTroupPacket structure. |
| [PartyDuelNoPacket](#partyduelnopacket) | Defines the PartyDuelNoPacket structure. |
| [PartyDuelRequestPacket](#partyduelrequestpacket) | Defines the PartyDuelRequestPacket structure. |
| [PartyDuelYesPacket](#partyduelyespacket) | Defines the PartyDuelYesPacket structure. |
| [PartyMemberRequestCancelPacket](#partymemberrequestcancelpacket) | Defines the PartyMemberRequestCancelPacket structure. |
| [PartyMemberRequestPacket](#partymemberrequestpacket) | Defines the PartyMemberRequestPacket structure. |
| [PartyRemoveMemberPacket](#partyremovememberpacket) | Defines the PartyRemoveMemberPacket structure. |
| [PartySkillUsePacket](#partyskillusepacket) | Defines the PartySkillUsePacket structure. |
| [PlayerAnglePacket](#playeranglepacket) | Defines the PlayerAnglePacket structure. |
| [PlayerBehavior2Packet](#playerbehavior2packet) | Defines the PlayerBehavior2Packet structure. |
| [PlayerBehaviorPacket](#playerbehaviorpacket) | Defines the PlayerBehaviorPacket structure. |
| [PlayerDestObjectPacket](#playerdestobjectpacket) | Defines the PlayerDestObjectPacket structure. |
| [PlayerMoved2Packet](#playermoved2packet) | Defines the PlayerMoved2Packet structure. |
| [PlayerMovedPacket](#playermovedpacket) | Defines the PlayerMovedPacket structure. |
| [PlayerPointGuildCombatPacket](#playerpointguildcombatpacket) | Defines the PlayerPointGuildCombatPacket structure. |
| [PutGoldBankPacket](#putgoldbankpacket) | Defines the PutGoldBankPacket structure. |
| [PutGoldBankToBankPacket](#putgoldbanktobankpacket) | Defines the PutGoldBankToBankPacket structure. |
| [PutItemBankPacket](#putitembankpacket) | Defines the PutItemBankPacket structure. |
| [PutItemBankToBankPacket](#putitembanktobankpacket) | Defines the PutItemBankToBankPacket structure. |
| [PutItemGuildBankPacket](#putitemguildbankpacket) | Defines the PutItemGuildBankPacket structure. |
| [QueryGetMailGoldPacket](#querygetmailgoldpacket) | (Empty) |
| [QueryGetMailItemPacket](#querygetmailitempacket) | (Empty) |
| [QueryPlayerData2Packet](#queryplayerdata2packet) | Defines the QueryPlayerData2Packet packet structure. |
| [QueryPlayerDataPacket](#queryplayerdatapacket) | Defines the QueryPlayerDataPacket packet structure. |
| [QueryPostMailPacket](#querypostmailpacket) | (Empty) |
| [QueryRemoveMailPacket](#queryremovemailpacket) | (Empty) |
| [QuestCheckPacket](#questcheckpacket) | (Empty) |
| [RangeAttackPacket](#rangeattackpacket) | Defines the RangeAttackPacket structure. |
| [ReadMailPacket](#readmailpacket) | (Empty) |
| [RemoveInventoryItemPacket](#removeinventoryitempacket) | Defines the RemoveInventoryItemPacket structure. |
| [RemoveItemLevelDownPacket](#removeitemleveldownpacket) | Defines the RemoveItemLevelDownPacket structure. |
| [RemoveTaskbarAppletPacket](#removetaskbarappletpacket) | (Empty) |
| [RemoveTaskbarItemPacket](#removetaskbaritempacket) | (Empty) |
| [RequestStatusPacket](#requeststatuspacket) | Defines the RequestStatusPacket structure. |
| [ScriptAddExperiencePacket](#scriptaddexperiencepacket) | Defines the ScriptAddExperiencePacket structure. |
| [ScriptAddGoldPacket](#scriptaddgoldpacket) | Defines the ScriptAddGoldPacket structure. |
| [ScriptCreateItemPacket](#scriptcreateitempacket) | Defines the ScriptCreateItemPacket structure. |
| [ScriptEquipItemPacket](#scriptequipitempacket) | Defines the ScriptEquipItemPacket structure. |
| [ScriptRemoveAllItemPacket](#scriptremoveallitempacket) | Defines the ScriptRemoveAllItemPacket structure. |
| [ScriptRemoveQuestPacket](#scriptremovequestpacket) | Defines the ScriptRemoveQuestPacket structure. |
| [SelectMapGuildCombatPacket](#selectmapguildcombatpacket) | Defines the SelectMapGuildCombatPacket structure. |
| [SelectPlayerGuildCombatPacket](#selectplayerguildcombatpacket) | Defines the SelectPlayerGuildCombatPacket structure. |
| [SellItemPacket](#sellitempacket) | (Empty) |
| [SetDestPositionPacket](#setdestpositionpacket) | Defines the SetDestPositionPacket packet structure. |
| [SetHairPacket](#sethairpacket) | Defines the SetHairPacket structure. |
| [SetQuestPacket](#setquestpacket) | Defines the SetQuestPacket structure. |
| [SetTargetPacket](#settargetpacket) | Defines the SetTargetPacket structure. |
| [SfxIdPacket](#sfxidpacket) | Defines the SfxIdPacket structure. |
| [ShipActMsgPacket](#shipactmsgpacket) | Defines the ShipActMsgPacket structure. |
| [StateModePacket](#statemodepacket) | (Empty) |
| [TagPacket](#tagpacket) | Defines the TagPacket structure. |
| [TaskbarSkillPacket](#taskbarskillpacket) | (Empty) |
| [TeleGuildCombatPacket](#teleguildcombatpacket) | Defines the TeleGuildCombatPacket structure. |
| [TeleSkillPacket](#teleskillpacket) | Defines the TeleSkillPacket structure. |
| [TextType](#texttype) | (Empty) |
| [TradeCancelPacket](#tradecancelpacket) | (Empty) |
| [TradePullPacket](#tradepullpacket) | Defines the TradePullPacket structure. |
| [TradePutGoldPacket](#tradeputgoldpacket) | (Empty) |
| [TradePutPacket](#tradeputpacket) | (Empty) |
| [TradeRequestPacket](#traderequestpacket) | (Empty) |
| [UseSkillPacket](#useskillpacket) | Defines the UseSkillPacket structure. |


---

## ActMsgPacket

Defines the ActMsgPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Message | Gets the message. |
| int | Parameter1 | Gets the first parameter. |
| int | Parameter2 | Gets the second parameter. |


## AddTaskbarAppletPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | SlotIndex | Gets the taskbar slot index. |
| uint | Type | Gets the taskbar shortcut type. |
| uint | ObjectId | Gets the taskbar object id. |
| uint | ObjectType | Gets the taskbar shortcut object type. |
| uint | ObjectIndex | Gets the taskbar object index. |
| uint | UserId | Gets the user id. |
| uint | ObjectData | Gets the taskbar object data. |
| string | Text | Gets the taskbar text object. |


## AddTaskbarItemPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | SlotLevelIndex | Gets the slot level index. |
| int | SlotIndex | Gets the taskbar slot index. |
| uint | Type | Gets the taskbar shortcut type. |
| uint | ObjectId | Gets the taskbar object id. |
| uint | ObjectType | Gets the taskbar shortcut object type. |
| uint | ObjectIndex | Gets the taskbar object index. |
| uint | UserId | Gets the user id. |
| uint | ObjectData | Gets the taskbar object data. |
| string | Text | Gets the taskbar text object. |


## AwakeningPacket

Defines the AwakeningPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Item | Gets the item id. |


## BlessednessCancelPacket

Defines the BlessednessCancelPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Item | Gets the item id. |


## BuyChipItemPacket

Defines the BuyChipItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Tab | Gets the tab. |
| byte | Id | Gets the id. |
| short | Quantity | Gets the quantity. |
| uint | ItemId | Gets the item id. |


## BuyItemPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Tab | Gets the tab. |
| byte | Slot | Gets the slot of the item. |
| short | Quantity | Gets the quantity of items. |
| int | ItemId | Gets the Item Id. |


## ChangeBankPasswordPacket

Defines the ChangeBankPasswordPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| string | OldPassword | Gets the old password. |
| string | NewPassword | Gets the new password. |
| uint | Id | Gets the id. |
| uint | ItemId | Gets the item id. |


## ChangeFacePacket

Defines the ChangeFacePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ObjectId | Gets the object id. |
| uint | FaceNumber | Gets the face number. |
| int | Cost | Gets the cost. |
| bool | UseCoupon | Gets if a coupon will be used. |


## ChangeJobPacket

Defines the ChangeJobPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Job | Gets the job. |
| bool | Gama | I have no idea what gama is. Probably game? |


## ChatPacket

Defines the ChatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| string | Message | Gets the chat message. |


## CloseBankWindowPacket

Defines the CloseBankWindowPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## CloseGuildBankWindow

Defines the CloseGuildBankWindow structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## CloseShopWindowPacket

Defines the CloseShopWindowPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## ConfirmBankPacket

Defines the ConfirmBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## CorrReqPacket

Defines the CorrReqPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ObjectId | Gets the object id. |


## DialogPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ObjectId | Gets the dialog owner object id. |
| string | Key | Gets the dialog key. |
| int | Param | Gets the first parameter. |
| int | QuestId | Gets the dialog quest id. |
| uint | MoverId | Gets the quest mover id. |
| uint | PlayerId | Gets the quest player id. |


## DoUseItemPacket

Describes the packet structure of the DOUSEITEM.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | UniqueItemId | Gets or sets the Unique Item Id. |
| int | ObjectId | Gets or sets the object id. |
| int | Part | Gets or sets the body part. |
| float | FlightSpeed | Gets or sets the item flight speed. |


## DoUseItemTargetPacket

Defines the DoUseItemTargetPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Material | Gets the material. |
| uint | Target | Gets the target. |


## DropGoldPacket

Defines the DropGoldPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Gold | Gets the amount of gold. |
| Vector3<float, float, float> | Position | Gets the position. |


## DropItemPacket

Defines the DropItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ItemType | Gets the item type |
| int | ItemUniqueId | Gets the unique item id. |
| int | ItemQuantity | Gets the item quantity. |
| Vector3<float, float, float> | Position | Gets the position. |


## DuelNoPacket

Defines the DuelNoPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |


## DuelRequestPacket

Defines the DuelRequestPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | SourcePlayerId | Gets the source player id. |
| uint | DestinationPlayerId | Gets the destination player id. |


## DuelYesPacket

Defines the DuelYesPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | SourcePlayerId | Gets the source player id. |
| uint | DestinationPlayerId | Gets the destination player id. |


## EquipItemPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | UniqueId | Gets the item unique id. |
| int | Part | Gets the equip item destination part. |


## ErrorPacket

Defines the ErrorPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Code | Gets the code. |
| int | Data | Gets the data. |


## ExpBoxInfoPacket

Defines the ExpBoxInfoPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| uint | ObjectId | Gets the object id. |


## ExperiencePacket

Defines the ExperiencePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| long | Experience | Gets the experience amount. |


## FocusObjectPacket

Defines the FocusObjectPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ObjectId | Gets the object id. |


## GetClockPacket

Defines the GetClockPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | SetBaseOfClient | Gets the SetBaseOfClient. |
| uint | ClientTime | Gets the client time |


## GetGoldBankPacket

Defines the GetGoldBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Slot | Gets the slot. |
| uint | Gold | Gets the amount of gold. |


## GetItemBankPacket

Defines the GetItemBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Slot | Gets the slot. |
| byte | Id | Gets the id. |
| short | ItemNumber | Gets the item number. |


## GetItemGuildBankPacket

Defines the GetItemGuildBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Id | Gets the id. |
| uint | ItemId | Gets the item id. |
| byte | Mode | Gets the mode. |


## GetItemGuildCombatPacket

Defines the GetItemGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## GetPenyaGuildGuildCombatPacket

Defines the GetPenyaGuildGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## GetPenyaPlayerGuildCombatPacket

Defines the GetPenyaPlayerGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## IncJobLevelPacket

Defines the IncJobLevelPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Id | Gets the id. |


## IncStatLevelPacket

Defines the IncStatLevelPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Id | Gets the id. |


## InGuildCombatPacket

Defines the InGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | GuildCombatType | Gets the guild combat type. |
| uint? | Penya | Gets the guild combat gold amount. |


## JoinGuildCombatPacket

Defines the JoinGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## JoinPacket

Defines the JoinPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | WorldId | Gets the World Id. |
| int | PlayerId | Gets the Player Id. |
| int | AuthenticationKey | Gets the Authentication key. |
| int | PartyId | Gets the player's party id. |
| int | GuildId | Gets the player's guild id. |
| int | GuildWarId | Gets the player's guild war id. |
| int | IdOfMulti | Gets the Id of multi |
| byte | Slot | Gets the player's slot. |
| string | PlayerName | Gets the player's name. |
| string | Username | Gets the player's account username. |
| string | Password | Gets the player's account password. |
| int | MessengerState | Gets the messenger state. |
| int | MessengerCount | Gets the messenger count. |


## KeepAlivePacket

Defines the KeepAlivePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## LocalPosFromIAPacket

Defines the LocalPosFromIAPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector3<float, float, float> | LocalPosition | Gets the local position. |
| uint | IAId | Gets the id of the IA. |


## MagicAttackPacket

Defines the MagicAttackPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | AttackMessage | Gets the attack message. |
| uint | ObjectId | Gets the target object id. |
| int | Parameter2 | Gets the second parameter. |
| int | Parameter3 | Gets the third parameter. |
| int | MagicPower | Gets the magic power. |
| int | IdSfxHit | Gets the id of the hit SFX. |


## MeleeAttack2Packet

Defines the MeleeAttack2Packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | AttackMessage | Gets the attack message. |
| uint | ObjectId | Gets the target object id. |
| int | Parameter2 | Gets the second parameter. |
| int | Parameter3 | Gets the third parameter. |


## MeleeAttackPacket

Defines the MeleeAttackPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | AttackMessage | Gets the attack message. |
| uint | ObjectId | Gets the object id. |
| int | UnknownParameter | Gets the unknown parameter. |
| int | AttackFlags | Gets the attack flags. |
| float | WeaponAttackSpeed | Gets the attack speed. |


## ModifyStatusPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| ushort | Strenght | Gets the strength. |
| ushort | Stamina | Gets the stamina. |
| ushort | Dexterity | Gets the dexterity. |
| ushort | Intelligence | Gets the intelligence. |


## MoveBankItemPacket

Defines the MoveBankItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | SourceIndex | Gets the source index. |
| int | Destinationindex | Gets the destination index. |


## MoveItemPacket

Defines the MoveItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | ItemType | Gets the Item type. |
| byte | SourceSlot | Gets the Item source slot. |
| byte | DestinationSlot | Gets the item destination slot. |


## MoverFocusPacket

Defines the MoverFocusPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |


## OpenBankWindowPacket

Defines the OpenBankWindowPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Id | Gets the id. |
| uint | ItemId | Gets the item id. |


## OpenGuildBankWindow

Defines the OpenGuildBankWindow structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## OpenShopWindowPacket

Defines the OpenShopWindowPacket packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ObjectId | Gets the selected object id. |


## OutGuildCombatPacket

Defines the OutGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## PartyAddMemberPacket

Defines the PartyAddMemberPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | LeaderId | Gets the leader id. |
| int | LeaderLevel | Gets the leader level. |
| int | LeaderJob | Gets the leader job. |
| uint | LeaderSex | Gets the leader sex. |
| uint | MemberId | Gets the member id. |
| int | MemberLevel | Gets the member level. |
| int | MemberJob | Gets the member job. |
| uint | MemberSex | Gets the member sex. |


## PartyChangeExperienceModePacket

Defines the PartyChangeExperienceModePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| int | ExperienceMode | Gets the experience mode. |


## PartyChangeItemModePacket

Defines the PartyChangeItemModePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| int | ItemMode | Gets the item mode. |


## PartyChangeLeaderPacket

Defines the PartyChangeLeaderPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | LeaderId | Gets the leader id. |
| uint | NewLeaderId | Gets the new leader id. |


## PartyChangeNamePacket

Defines the PartyChangeNamePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| string | Name | Gets the name. |


## PartyChangeTroupPacket

Defines the PartyChangeTroupPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| bool | SendName | Gets if a name was sent. |
| string | Name | Gets the name. |


## PartyDuelNoPacket

Defines the PartyDuelNoPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |


## PartyDuelRequestPacket

Defines the PartyDuelRequestPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | SourcePlayerId | Gets the source player id. |
| uint | DestinationPlayerId | Gets the destination player id. |


## PartyDuelYesPacket

Defines the PartyDuelYesPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | SourcePlayerId | Gets the source player id. |
| uint | DestinationPlayerId | Gets the destination player id. |


## PartyMemberRequestCancelPacket

Defines the PartyMemberRequestCancelPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | LeaderId | Gets the leader id. |
| uint | MemberId | Gets the member id. |
| int | Mode | Gets the mode. |


## PartyMemberRequestPacket

Defines the PartyMemberRequestPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| uint | MemberId | Gets the member id. |
| bool | Troup | Gets if it's a troup. |


## PartyRemoveMemberPacket

Defines the PartyRemoveMemberPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | LeaderId | (Empty) |
| uint | MemberId | (Empty) |


## PartySkillUsePacket

Defines the PartySkillUsePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| int | SkillId | Gets the skill id. |


## PlayerAnglePacket

Defines the PlayerAnglePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| float | Angle | Gets the Angle. |
| float | AngleX | Gets the X angle. |


## PlayerBehavior2Packet

Defines the PlayerBehavior2Packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector3<float, float, float> | BeginPosition | Gets the BeginPosition. |
| Vector3<float, float, float> | DestinationPosition | Gets the DestinationPosition. |
| float | Angle | Gets the Angle. |
| float | AngleX | Gets the X angle. |
| float | AccPower | Gets the power. |
| float | TurnAngle | Gets the turn angle. |
| uint | State | Gets the state. |
| uint | StateFlag | Gets the state flag. |
| uint | Motion | Gets the motion. |
| int | MotionEx | Gets the motion ex. |
| int | Loop | Gets the loop. |
| uint | MotionOption | Gets the motion option. |
| long | TickCount | Gets the tick count. |


## PlayerBehaviorPacket

Defines the PlayerBehaviorPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector3<float, float, float> | BeginPosition | Gets the BeginPosition. |
| Vector3<float, float, float> | DestinationPosition | Gets the DestinationPosition. |
| float | Angle | Gets the Angle. |
| uint | State | Gets the state. |
| uint | StateFlag | Gets the state flag. |
| uint | Motion | Gets the motion. |
| int | MotionEx | Gets the motion ex. |
| int | Loop | Gets the loop. |
| uint | MotionOption | Gets the motion option. |
| long | TickCount | Gets the tick count. |


## PlayerDestObjectPacket

Defines the PlayerDestObjectPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | TargetObjectId | Gets the target object id. |
| float | Distance | Gets the distance to the target. |


## PlayerMoved2Packet

Defines the PlayerMoved2Packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector3<float, float, float> | BeginPosition | Gets the BeginPosition. |
| Vector3<float, float, float> | DestinationPosition | Gets the DestinationPosition. |
| float | Angle | Gets the Angle. |
| float | AngleX | Gets the X angle. |
| float | AccPower | Gets the power. |
| float | TurnAngle | Gets the turn angle. |
| uint | State | Gets the state. |
| uint | StateFlag | Gets the state flag. |
| uint | Motion | Gets the motion. |
| int | MotionEx | Gets the motion ex. |
| int | Loop | Gets the loop. |
| uint | MotionOption | Gets the motion option. |
| long | TickCount | Gets the tick count. |


## PlayerMovedPacket

Defines the PlayerMovedPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector3<float, float, float> | BeginPosition | Gets the BeginPosition. |
| Vector3<float, float, float> | DestinationPosition | Gets the DestinationPosition. |
| float | Angle | Gets the Angle. |
| uint | State | Gets the object state (MovingFlag). |
| uint | StateFlag | Gets the state flag. (Motion flag) |
| uint | Motion | Gets the motion. |
| int | MotionEx | Gets the motion ex. |
| int | Loop | Gets the loop. |
| uint | MotionOption | Gets the motion option. |
| long | TickCount | Gets the tick count. |


## PlayerPointGuildCombatPacket

Defines the PlayerPointGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## PutGoldBankPacket

Defines the PutGoldBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Slot | Gets the slot. |
| uint | Gold | Gets the amount of gold. |


## PutGoldBankToBankPacket

Defines the PutGoldBankToBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Flag | Gets the flag (always 0). |
| byte | DestinationSlot | Gets the destination slot. |
| byte | SourceSlot | Gets the source slot. |
| uint | Gold | Gets the amount of gold. |


## PutItemBankPacket

Defines the PutItemBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Slot | Gets the slot. |
| byte | Id | Gets the id. |
| short | ItemNumber | Gets the iten number. |


## PutItemBankToBankPacket

Defines the PutItemBankToBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Flag | Gets the flag (always 1). |
| byte | DestinationSlot | Gets the destination slot. |
| byte | SourceSlot | Gets the source slot. |
| byte | Id | Gets the id. |
| short | ItemNumber | Gets the item number. |


## PutItemGuildBankPacket

Defines the PutItemGuildBankPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Id | (Empty) |
| uint | ItemId | (Empty) |
| byte | Mode | (Empty) |


## QueryGetMailGoldPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | MailId | Gets the id of the mail |


## QueryGetMailItemPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | MailId | Gets the id of the mail |


## QueryPlayerData2Packet

Defines the QueryPlayerData2Packet packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Size | Gets the size of the list. |
| Dictionary`2<uint, int> | PlayerDictionary | Gets the player id and version. |


## QueryPlayerDataPacket

Defines the QueryPlayerDataPacket packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | PlayerId | Gets the player id. |
| int | Version | Gets the version. |


## QueryPostMailPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | ItemSlot | Gets the slot of the item. |
| short | ItemQuantity | Gets the quantity of the item. |
| string | Receiver | Gets the receiver's name. |
| int | Gold | Gets the amount of gold. |
| string | Title | Gets the title of the mail. |
| string | Text | Gets the text of the mail. |


## QueryRemoveMailPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | MailId | Gets the id of the mail. |


## QuestCheckPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | QuestId | Gets the quest id. |
| bool | Checked | Gets the quest checked state. |


## RangeAttackPacket

Defines the RangeAttackPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | AttackMessage | Gets the attack message. |
| uint | ObjectId | Gets the object id. |
| uint | ItemId | Gets the item id. |
| int | IdSfxHit | Gets the id of the hit SFX. |


## ReadMailPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | MailId | Gets the id of the mail |


## RemoveInventoryItemPacket

Defines the RemoveInventoryItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | ItemUniqueId | Gets the unique item id. |
| int | ItemQuantity | Gets the item quantity. |


## RemoveItemLevelDownPacket

Defines the RemoveItemLevelDownPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Id | Gets the id. |


## RemoveTaskbarAppletPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | SlotIndex | Gets the slot index from the applet taskbar to be removed. |


## RemoveTaskbarItemPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | SlotLevelIndex | Gets the slot level index from the item taskbar to be removed. |
| int | SlotIndex | Gets the slot index from the applet taskbar to be removed. |


## RequestStatusPacket

Defines the RequestStatusPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## ScriptAddExperiencePacket

Defines the ScriptAddExperiencePacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| long | Experience | Gets the id. |


## ScriptAddGoldPacket

Defines the ScriptAddGoldPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Gold | Gets the gold. |


## ScriptCreateItemPacket

Defines the ScriptCreateItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | ItemType | Gets the item type. |
| uint | ItemId | Gets the item id. |
| short | Quantity | Gets the quantity. |
| int | Option | Gets the option. |


## ScriptEquipItemPacket

Defines the ScriptEquipItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ItemId | Gets the item id. |
| int | Option | Gets the option. |


## ScriptRemoveAllItemPacket

Defines the ScriptRemoveAllItemPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | ItemId | Gets the item id. |


## ScriptRemoveQuestPacket

Defines the ScriptRemoveQuestPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | QuestId | Gets the gold. |


## SelectMapGuildCombatPacket

Defines the SelectMapGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Map | Gets the map id. |


## SelectPlayerGuildCombatPacket

Defines the SelectPlayerGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| bool | Window | Gets the window. |
| uint? | DefenderId | Gets the defender id. |
| int? | Size | Gets the SelectPlayer size. |
| Nullable`1[]<int, long, int, object, bool, bool, bool> | SelectPlayer | Gets the players to select. |


## SellItemPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | ItemUniqueId | Gets the item's unique id. |
| short | Quantity | Gets the item quantity to sell. |


## SetDestPositionPacket

Defines the SetDestPositionPacket packet structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| float | X | Gets the X coordinate. |
| float | Y | Gets the Y coordinate. |
| float | Z | Gets the Z coordinate. |
| bool | Forward | Gets the forward state. |


## SetHairPacket

Defines the SetHairPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | HairId | Gets the hair id. |
| byte | R | Gets the red color. |
| byte | G | Gets the green color. |
| byte | B | Gets the blue color. |
| bool | UseCoupon | Gets if a coupon will be used. |


## SetQuestPacket

Defines the SetQuestPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | QuestId | Gets the quest id. |
| int | State | Gets the state. |


## SetTargetPacket

Defines the SetTargetPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | TargetId | Gets the target id. |
| int | TargetMode | Gets a value indicating whether target should be cleared or not. |


## SfxIdPacket

Defines the SfxIdPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Target | Gets the target id. |
| int | IdSfxHit | Gets the id of the hit SFX. |
| uint | Type | Gets the type. |
| uint | Skill | Gets the skill. |
| int | MaxDamageCount | Gets the max damage count. |


## ShipActMsgPacket

Defines the ShipActMsgPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Message | Gets the message. |
| int | Parameter1 | Gets the first parameter. |
| int | Parameter2 | Gets the second parameter. |
| uint | Ship | Gets the ship. |


## StateModePacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | StateMode | Gets the client state mode. |
| byte | Flag | Gets the client state mode flag. |


## TagPacket

Defines the TagPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | TargetId | Gets the target id. |
| string | Message | Gets the message. |


## TaskbarSkillPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| List`1<Shortcut<int, uint, uint, uint, uint, uint, uint, string>> | Skills | (Empty) |


## TeleGuildCombatPacket

Defines the TeleGuildCombatPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## TeleSkillPacket

Defines the TeleSkillPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| Vector3<float, float, float> | Position | Gets the position |


## TextType

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |


## TradeCancelPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Mode | Gets the trade cancel mode. |


## TradePullPacket

Defines the TradePullPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Slot | Gets the slot. |


## TradePutGoldPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| int | Gold | Gets the amount of gold the player has placed in the trade. |


## TradePutPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| byte | Position | Gets the target position slot in the trade container. |
| byte | ItemType | Gets the item type. |
| byte | ItemUniqueId | Gets the item unique id. |
| short | Count | Gets the amount of items to put into the trade. |


## TradeRequestPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | TargetId | Gets the target object id for trade. |


## UseSkillPacket

Defines the UseSkillPacket structure.

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| ushort | Type | (Empty) |
| ushort | Id | (Empty) |
| uint | ObjectId | (Empty) |
| int | UseSkill | (Empty) |
| bool | Control | (Empty) |

