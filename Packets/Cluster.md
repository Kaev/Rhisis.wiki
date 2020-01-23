# Cluster packets

| Packet id | Description |
| --------- | ----------- |
| [CreatePlayerPacket](#createplayerpacket) | (Empty) |
| [DeletePlayerPacket](#deleteplayerpacket) | (Empty) |
| [GetPlayerListPacket](#getplayerlistpacket) | (Empty) |
| [PreJoinPacket](#prejoinpacket) | (Empty) |
| [QueryTickCountPacket](#querytickcountpacket) | (Empty) |


---

## CreatePlayerPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| string | Username | (Empty) |
| string | Password | (Empty) |
| int | Slot | (Empty) |
| string | Name | (Empty) |
| int | FaceId | (Empty) |
| int | CostumeId | (Empty) |
| int | SkinSet | (Empty) |
| int | HairMeshId | (Empty) |
| uint | HairColor | (Empty) |
| byte | Gender | (Empty) |
| int | Job | (Empty) |
| int | HeadMesh | (Empty) |
| int | BankPassword | (Empty) |
| int | AuthenticationKey | (Empty) |


## DeletePlayerPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| string | Username | (Empty) |
| string | Password | (Empty) |
| string | PasswordConfirmation | (Empty) |
| int | CharacterId | (Empty) |
| int | AuthenticationKey | (Empty) |


## GetPlayerListPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| string | BuildVersion | (Empty) |
| int | AuthenticationKey | (Empty) |
| string | Username | (Empty) |
| string | Password | (Empty) |
| int | ServerId | (Empty) |


## PreJoinPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| string | Username | (Empty) |
| int | CharacterId | (Empty) |
| string | CharacterName | (Empty) |
| int | BankCode | (Empty) |


## QueryTickCountPacket

(Empty)

### Structure

| Type | Name | Description |
| ---- | ---- | ----------- |
| uint | Time | (Empty) |

