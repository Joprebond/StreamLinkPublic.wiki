8# Action Item Enums

Companion page to [Action Items](action-items.md). This page documents every enum referenced by
a class in `com.jopre.streamlink.action.type` (either directly, or through a nested supporting
type such as `Equipment`).

Most of these enums are annotated with Gson's `@SerializedName`, which means the **JSON value**
written in a config file can differ from the Java constant name. Where an enum has no
`@SerializedName` annotations, Gson falls back to the raw enum constant name (see
[`VariableMathOperation`](#variablemathoperation) below for the one case where that applies).

---

## `ActionItemType`

Package: `com.jopre.streamlink.action` · Discriminator field: `itemType` (present on every
Action Item — see [Action Items → Common Fields](action-items.md#common-fields-inherited-from-actionitem))

| Constant | JSON Value | Action Item Class | Description                                      |
|---|---|---|--------------------------------------------------|
| `COMMAND_ACTION` | `command-action` | `CommandActionItem` | This will run a minecraft command on the server  |
| `TOAST_ACTION` | `toast-action` | `ToastActionItem` | _Perform a Minecraft toast_                      |
| `MONSTER_ACTION` | `monster-action` | `MonsterActionItem` | _Summon a mob (hostile or passive)_              |
| `EFFECT_ACTION` | `effect-action` | `EffectActionItem` | _Gives the targetted Player an effect_           |
| `GIVE_ACTION` | `give-action` | `GiveActionItem` | _Give the Player an item_                        |
| `CHAT_ACTION` | `chat-action` | `ChatActionItem` | _Send a message to the client chat_              |
| `MOVE_PLAYER` | `move-player` | `MovePlayerActionItem` | _Move The Player along the x, y or z planes_     |
| `PLAY_SOUND` | `play-sound` | `PlaySoundActionItem` | _Play a sound_                                   |
| `VARIABLE_STORAGE` | `variable-storage` | `VariableStorageActionItem` | _Declares a variable_                            |
| `SLEEP_ACTION` | `sleep` | `SleepActionItem` | _TODO: Pause the execution of an action_         |
| `VARIABLE_MATH` | `variable-math` | `VariableMathActionItem` | _Performs arithmetic operations on a variable_   |
| `VARIABLE_PERSISTENCE` | `variable-persistence` | `VariablePersistenceActionItem` | _Loads Variables to Disk or Loads them for Disk_ |
| `VARIABLE_VALUE` | `variable-value` | `VariableValueActionItem` | _Set the value to a variable already declared_   |


---

## `TimeUnits`

Package: `com.jopre.streamlink.action` · Used by: [`SleepActionItem`](action-items.md#sleepactionitem) (`timeUnit` field)

| Constant | JSON Value | Description                      |
|---|---|----------------------------------|
| `SLEEP_TIME_TICKS` | `ticks` | _Duration in minecraft ticks_    |
| `SLEEP_TIME_SECONDS` | `seconds` | _Duration in real life sections_ |
| `SLEEP_TIME_MINUTES` | `minutes` | _Duration in real life minutes_  |

---

## `VariableMathOperation`

Package: `com.jopre.streamlink.action.type` · Used by: [`VariableMathActionItem`](action-items.md#variablemathactionitem) (`operation` field)

| Constant         | JSON Value | Description                           |
|------------------|---|---------------------------------------|
| `ADDITION`       | `ADDITION` | _Addition of two values_              |
| `SUBTRACTION`    | `SUBTRACTION` | _Subtration of two values._           |
| `MULTIPLICATION` | `MULTIPLICATION` | _Multiply two values_                 |
| `DIVISION`       | `DIVISION` | _Divide two values_                   |
| `MIN`            | `DIVISION` | _Get the minimum value of two values_ |
| `MAX`            | `DIVISION` | _Get the maximum value of two values  |

---

## `VariableDataType`

Package: `com.jopre.streamlink.variable` · Used by: [`VariableStorageActionItem`](action-items.md#variablestorageactionitem) (`dataType`)

| Constant | JSON Value | Description                                            |
|---|---|--------------------------------------------------------|
| `STRING` | `string` | _Data Type to store string values_                     |
| `INTEGER` | `integer` | _Data type to store Whole numbers_                     |
| `DECIMAL` | `decimal` | _Data type to store floating point number (e.g. 3.14)_ |
| `BOOLEAN` | `boolean` | _Stores TRUE or FALSE values_                         |

---

## `VariableScope`

Package: `com.jopre.streamlink.variable` · Used by: [`VariableStorageActionItem`](action-items.md#variablestorageactionitem) (`variableScope` field)

| Constant | JSON Value | Description                                                               |
|---|---|---------------------------------------------------------------------------|
| `PROVIDER` | `provider` | _Variables that are sent from a provider (like twitch, etc)_              |
| `ACTION` | `action` | _Variables that will only be around for a specific action being executed_ |
| `EVENT` | `event` | _Variables that will have scope when processing an event from a provider_ |
| `GLOBAL` | `global` | _Variables that will have scope outside the events from a provider_       |
| `SYSTEM` | `system` | _Reserved for variables created in streamlink_                            |

---

## `EquipmentSlot`

Package: `com.jopre.streamlink.action.items` · Used by: `Equipment.slot`, a supporting type
referenced by [`GiveActionItem`](action-items.md#giveactionitem) (`itemToGive`) and
[`MonsterActionItem`](action-items.md#monsteractionitem) (`equipment`)

| Constant | JSON Value | Description               |
|---|---|---------------------------|
| `HEAD` | `head` | _Mob head equipment slot_ |
| `BODY` | `body` | _Mob body equipment slot_ |
| `LEGS` | `legs` | _Mob legs equipment slot_ |
| `FEET` | `feet` | _Mob feet equipment slot_ |
| `MAIN_HAND` | `main-hand` | _The Mobs main hand slot_ |
| `OFF_HAND` | `off-hand` | _The Mobs off-hand slot_  |
