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

| Constant | JSON Value | Action Item Class | Description                                     |
|---|---|---|-------------------------------------------------|
| `COMMAND_ACTION` | `command-action` | `CommandActionItem` | This will run a minecraft command on the server |
| `TOAST_ACTION` | `toast-action` | `ToastActionItem` | _TODO: description_                             |
| `MONSTER_ACTION` | `monster-action` | `MonsterActionItem` | _TODO: description_                             |
| `EFFECT_ACTION` | `effect-action` | `EffectActionItem` | _TODO: description_                             |
| `GIVE_ACTION` | `give-action` | `GiveActionItem` | _TODO: description_                             |
| `CHAT_ACTION` | `chat-action` | `ChatActionItem` | _TODO: description_                             |
| `MOVE_PLAYER` | `move-player` | `MovePlayerActionItem` | _TODO: description_                             |
| `PLAY_SOUND` | `play-sound` | `PlaySoundActionItem` | _TODO: description_                             |
| `VARIABLE_STORAGE` | `variable-storage` | `VariableStorageActionItem` | _TODO: description_                             |
| `SLEEP_ACTION` | `sleep` | `SleepActionItem` | _TODO: description_                             |
| `VARIABLE_MATH` | `variable-math` | `VariableMathActionItem` | _TODO: description_                             |
| `DUMMY` | `dummy` | `DummyActionItem` | _TODO: description_                             |
| `VARIABLE_PERSISTENCE` | `variable-persistence` | `VariablePersistenceActionItem` | _TODO: description_                             |
| `VARIABLE_VALUE` | `variable-value` | `VariableValueActionItem` | _TODO: description_                             |

> Note: `ActionItemDeserializer` also falls back to `DummyActionItem` for any `itemType` value
> that doesn't match one of the constants above (including a missing/unrecognized value), not
> just the literal `dummy` value.

---

## `TimeUnits`

Package: `com.jopre.streamlink.action` · Used by: [`SleepActionItem`](action-items.md#sleepactionitem) (`timeUnit` field)

| Constant | JSON Value | Description |
|---|---|---|
| `SLEEP_TIME_TICKS` | `ticks` | _TODO: description_ |
| `SLEEP_TIME_SECONDS` | `seconds` | _TODO: description_ |
| `SLEEP_TIME_MINUTES` | `minutes` | _TODO: description_ |

---

## `VariableMathOperation`

Package: `com.jopre.streamlink.action.type` · Used by: [`VariableMathActionItem`](action-items.md#variablemathactionitem) (`operation` field)

| Constant | JSON Value | Description |
|---|---|---|
| `ADDITION` | `ADDITION` | _TODO: description_ |
| `SUBTRACTION` | `SUBTRACTION` | _TODO: description_ |
| `MULTIPLICATION` | `MULTIPLICATION` | _TODO: description_ |
| `DIVISION` | `DIVISION` | _TODO: description_ |

> Note: unlike the other enums on this page, `VariableMathOperation` has no `@SerializedName`
> annotations, so its JSON value is the raw, upper-case Java constant name rather than a
> lower-case/hyphenated string. Worth confirming whether that's intentional or should be
> brought in line with the rest of the config format.

---

## `VariableDataType`

Package: `com.jopre.streamlink.variable` · Used by: [`VariableStorageActionItem`](action-items.md#variablestorageactionitem) (`dataType`)

> **Updated:** previously also used by `VariableMathActionItem`'s `outputType` field — that field
> has since been removed from the class (see the note on
> [`VariableMathActionItem`](action-items.md#variablemathactionitem)), so `VariableStorageActionItem`
> is now the only remaining user of this enum among the Action Items.

| Constant | JSON Value | Description |
|---|---|---|
| `STRING` | `string` | _TODO: description_ |
| `INTEGER` | `integer` | _TODO: description_ |
| `DECIMAL` | `decimal` | _TODO: description_ |
| `BOOLEAN` | `boolean` | _TODO: description_ |

---

## `VariableScope`

Package: `com.jopre.streamlink.variable` · Used by: [`VariableStorageActionItem`](action-items.md#variablestorageactionitem) (`variableScope` field)

| Constant | JSON Value | Description |
|---|---|---|
| `PROVIDER` | `provider` | _TODO: description_ |
| `ACTION` | `action` | _TODO: description_ |
| `EVENT` | `event` | _TODO: description_ |
| `GLOBAL` | `global` | _TODO: description_ |
| `SYSTEM` | `system` | _TODO: description_ |

---

## `EquipmentSlot`

Package: `com.jopre.streamlink.action.items` · Used by: `Equipment.slot`, a supporting type
referenced by [`GiveActionItem`](action-items.md#giveactionitem) (`itemToGive`) and
[`MonsterActionItem`](action-items.md#monsteractionitem) (`equipment`)

| Constant | JSON Value | Description |
|---|---|---|
| `HEAD` | `head` | _TODO: description_ |
| `BODY` | `body` | _TODO: description_ |
| `LEGS` | `legs` | _TODO: description_ |
| `FEET` | `feet` | _TODO: description_ |
| `MAIN_HAND` | `main-hand` | _TODO: description_ |
| `OFF_HAND` | `off-hand` | _TODO: description_ |
