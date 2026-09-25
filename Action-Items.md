# Action Items

Source package: `com.jopre.streamlink.action.type`

An **Action Item** is a single step in a StreamLink action list (see `com.jopre.streamlink.action.Action`
/ `ActionList`) — for example "send a chat message," "give the player an item," or "sleep for N
seconds." Each concrete class below extends the abstract `com.jopre.streamlink.action.ActionItem`
base class and represents one JSON object in an action's step array.

Enums referenced by these classes are documented separately on the
[Action Item Enums](Action-Item-Enums) page and linked from the relevant field below.

## How an Action Item is deserialized

`ActionItemDeserializer` reads the `itemType` field of each JSON object, maps it to an
`ActionItemType` constant, and deserializes the object into the matching class listed in the
table below. If `itemType` is missing or doesn't match a known value, it falls back to
`DummyActionItem`.

| `itemType` JSON value | Action Item Class |
|---|---|
| `chat-action` | [`ChatActionItem`](#chatactionitem) |
| `command-action` | [`CommandActionItem`](#commandactionitem) |
| `dummy` (or unrecognized) | [`DummyActionItem`](#dummyactionitem) |
| `effect-action` | [`EffectActionItem`](#effectactionitem) |
| `give-action` | [`GiveActionItem`](#giveactionitem) |
| `monster-action` | [`MonsterActionItem`](#monsteractionitem) |
| `move-player` | [`MovePlayerActionItem`](#moveplayeractionitem) |
| `play-sound` | [`PlaySoundActionItem`](#playsoundactionitem) |
| `sleep` | [`SleepActionItem`](#sleepactionitem) |
| `toast-action` | [`ToastActionItem`](#toastactionitem) |
| `variable-math` | [`VariableMathActionItem`](#variablemathactionitem) |
| `variable-persistence` | [`VariablePersistenceActionItem`](#variablepersistenceactionitem) |
| `variable-storage` | [`VariableStorageActionItem`](#variablestorageactionitem) |
| `variable-value` | [`VariableValueActionItem`](#variablevalueactionitem) |

## Common Fields (inherited from `ActionItem`)

Every Action Item below inherits these two fields from the abstract `ActionItem` base class, in
addition to whatever fields are listed in its own section.

| Field | JSON Key | Data Type | Description                                                                                            |
|---|---|---|--------------------------------------------------------------------------------------------------------|
| `itemType` | `itemType` | [`ActionItemType`](action-item-enums.md#actionitemtype) | What Type of action are we performing                                                                  |
| `target` | `target` | String | What player are you targetting with the action. Can use the variable #MINECRAFT.ME# to target yourself |

## Supporting Types

A few Action Items below don't use primitive fields directly but instead reference these small
supporting classes from `com.jopre.streamlink.action.items`. They aren't Action Items themselves,
so they aren't full sections, but their fields are documented here since they show up in the
sample JSON for [`GiveActionItem`](#giveactionitem) and [`MonsterActionItem`](#monsteractionitem).

### `Equipment`

| Field | JSON Key | Data Type | Description                                             |
|---|---|---|---------------------------------------------------------|
| `itemName` | `itemName` | String | What is the ID of the item to give                      |
| `slot` | `slot` | [`EquipmentSlot`](action-item-enums.md#equipmentslot) | IF the equipment is to be put in a slot what slot is it |
| `enchantments` | `enchantments` | List of `Enchantment` | If enchanting the item. This is the list of enchants    |

### `Enchantment`

| Field | JSON Key | Data Type | Description                        |
|---|---|---|------------------------------------|
| `enchantName` | `enchantName` | String | what is the ID of the enchantment_ |
| `enchantLevel` | `enchantLevel` | Integer | WHat level are we enchanting at    |

### `Attribute`

| Field | JSON Key | Data Type | Description                                                                                                          |
|---|---|---|----------------------------------------------------------------------------------------------------------------------|
| `attributeKey` | `attributeKey` | String | What is the ID of the attribute. Check the minecraft documentation for the correct values for your minecraft version |
| `attributeValue` | `attributeValue` | Double | What value are we setting for the attribute                                                                          |

---

## `ChatActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description                                              |
|---|---|---|----------------------------------------------------------|
| `chatMessage` | `chatMessage` | String | What is the chat message for to send to the local player |

**Sample JSON**

```json
{
  "itemType": "chat-action",
  "target": "streamer",
  "chatMessage": "Thanks for the raid, #event.user-name#!"
}
```

---

## `CommandActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description                               |
|---|---|---|-------------------------------------------|
| `commandName` | `commandName` | String | What is the minecraft command to execuate |

**Sample JSON**

```json
{
  "itemType": "command-action",
  "target": "console",
  "commandName": "give @a minecraft:diamond 1"
}
```

---

## `DummyActionItem`

_TODO: description_

This item has no fields beyond the [common fields](#common-fields-inherited-from-actionitem). It
is also used automatically by `ActionItemDeserializer` as a fallback whenever `itemType` is
missing or doesn't match any known `ActionItemType` value.

**Sample JSON**

```json
{
  "itemType": "dummy",
  "target": "none"
}
```

---

## `EffectActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description                                                     |
|---|---|---|-----------------------------------------------------------------|
| `effectName` | `effectName` | String | What is the ID of the effect to give to the target              |
| `amplifier` | `amplifier` | Integer | The amplifier for the effect 0 = Level 1, 1 = level 2 and so on |
| `duration` | `duration` | Integer | The duration of the effect.                                     |

**Sample JSON**

```json
{
  "itemType": "effect-action",
  "target": "player",
  "effectName": "minecraft:speed",
  "amplifier": 1,
  "duration": 200
}
```

---

## `GiveActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description                          |
|---|---|---|--------------------------------------|
| `itemToGive` | `itemToGive` | List of [`Equipment`](#equipment) | Give One or more items to the target |

**Sample JSON**

```json
{
  "itemType": "give-action",
  "target": "player",
  "itemToGive": [
    {
      "itemName": "minecraft:diamond_sword",
      "slot": "main-hand",
      "enchantments": [
        { "enchantName": "sharpness", "enchantLevel": 3 }
      ]
    }
  ]
}
```

---

## `MonsterActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `monsterName` | `monsterName` | String | _TODO: description_ |
| `displayName` | `displayName` | String | _TODO: description_ |
| `monsterEffects` | `monsterEffects` | List of [`EffectActionItem`](#effectactionitem) | _TODO: description_ |
| `tagList` | `tagList` | List of String | _TODO: description_ |
| `glowing` | `glowing` | Boolean | _TODO: description_ |
| `persistent` | `persistent` | Boolean | _TODO: description_ |
| `equipment` | `equipment` | List of [`Equipment`](#equipment) | _TODO: description_ |
| `attributeList` | `attributeList` | List of [`Attribute`](#attribute) | _TODO: description_ |
| `immuneToZombification` | `immuneToZombification` | Boolean | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "monster-action",
  "target": "world",
  "monsterName": "minecraft:zombie",
  "displayName": "Twitch Raider",
  "monsterEffects": [
    {
      "itemType": "effect-action",
      "target": "monster",
      "effectName": "minecraft:speed",
      "amplifier": 2,
      "duration": 400
    }
  ],
  "tagList": ["streamlink-spawn"],
  "glowing": true,
  "persistent": true,
  "equipment": [
    { "itemName": "minecraft:iron_helmet", "slot": "head", "enchantments": [] }
  ],
  "attributeList": [
    { "attributeKey": "generic.max_health", "attributeValue": 40.0 }
  ],
  "immuneToZombification": true
}
```

---

## `MovePlayerActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `moveX` | `moveX` | Double | _TODO: description_ |
| `moveY` | `moveY` | Double | _TODO: description_ |
| `moveZ` | `moveZ` | Double | _TODO: description_ |
| `relative` | `relative` | Boolean | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "move-player",
  "target": "player",
  "moveX": 10.5,
  "moveY": 64.0,
  "moveZ": -3.0,
  "relative": true
}
```

---

## `PlaySoundActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `soundName` | `soundName` | String | _TODO: description_ |
| `soundSource` | `soundSource` | String | _TODO: description_ |
| `volume` | `volume` | Float | _TODO: description_ |
| `pitch` | `pitch` | Float | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "play-sound",
  "target": "player",
  "soundName": "minecraft:entity.player.levelup",
  "soundSource": "MASTER",
  "volume": 1.0,
  "pitch": 1.0
}
```

---

## `SleepActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `sleepTime` | `sleepTime` | Integer | _TODO: description_ |
| `timeUnit` | `timeUnit` | [`TimeUnits`](action-item-enums.md#timeunits) | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "sleep",
  "target": "action-queue",
  "sleepTime": 5,
  "timeUnit": "seconds"
}
```

---

## `ToastActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `title` | `title` | String | _TODO: description_ |
| `message` | `message` | String | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "toast-action",
  "target": "player",
  "title": "New Follower!",
  "message": "{{event.user-name}} just followed the channel!"
}
```

---

## `VariableMathActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `inputVariableName` | `inputVariableName` | String | _TODO: description_ |
| `outputVarName` | `outputVarName` | String | _TODO: description_ |
| `inputOperand` | `inputOperand` | String | _TODO: description_ |
| `operation` | `operation` | [`VariableMathOperation`](action-item-enums.md#variablemathoperation) | _TODO: description_ |

> **Updated:** the `outputType` field (`VariableDataType`) documented here previously has been
> removed from `VariableMathActionItem` in the current source — it no longer has a field by that
> name. The sample JSON below has been updated to match.

**Sample JSON**

```json
{
  "itemType": "variable-math",
  "target": "none",
  "inputVariableName": "stream.follower-count",
  "outputVarName": "stream.follower-count",
  "inputOperand": "1",
  "operation": "ADDITION"
}
```

---

## `VariablePersistenceActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `saveVariables` | `saveVariables` | Boolean | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "variable-persistence",
  "target": "none",
  "saveVariables": true
}
```

---

## `VariableStorageActionItem`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `varName` | `varName` | String | _TODO: description_ |
| `varValue` | `varValue` | String | _TODO: description_ |
| `variableScope` | `variableScope` | [`VariableScope`](action-item-enums.md#variablescope) | _TODO: description_ |
| `dataType` | `dataType` | [`VariableDataType`](action-item-enums.md#variabledatatype) | _TODO: description_ |
| `deleteValue` | `deleteValue` | Boolean | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "variable-storage",
  "target": "none",
  "varName": "stream.last-raider",
  "varValue": "{{event.user-name}}",
  "variableScope": "global",
  "dataType": "string",
  "deleteValue": false
}
```

---

## `VariableValueActionItem`

_TODO: description_ — new since the last wiki pass; not yet present in the deployed docs.

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `variableName` | `variableName` | String | _TODO: description_ |
| `variableValue` | `variableValue` | String | _TODO: description_ |

**Sample JSON**

```json
{
  "itemType": "variable-value",
  "target": "none",
  "variableName": "stream.last-raider",
  "variableValue": "{{event.user-name}}"
}
```

---

## `BossBarActionItem`
_Description_ — This action Item will display and update a boss bar


| Field | JSON Key | Data Type | Description                                                                     |
|---|---|---|---------------------------------------------------------------------------------|
| `bossBarName` | `bossBarName` | String | _The Uniqueue Minecraft ID of the bossbar_                                      |
| `bossBarDesc` | `bossBarDesc` | String | _The Title of the boss bar on screen_                                           |
| `curAmountVarName` | `curAmountVarName` | String | _The Variable Name which contains the current progress amount for the boss bar_ |
| `totAmountVarName` | `totAmountVarName` | String | _The Variable Name which contains the amount to complete the boss bar_ |

```json
{
  "bossBarName": "stream-link-bar",
  "bossBarDesc": "Current Level #stream-link-level# (#stream-link-current-xp#/#stream-link-xp-goal#)",
  "curAmountVarName": "stream-link-current-xp",
  "totAmountVarName": "stream-link-xp-goal",
  "itemType": "boss-bar",
  "target": "#MINECRAFT.ME#"
}
```
```