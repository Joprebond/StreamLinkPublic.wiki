# Conditions

Source package: `com.jopre.streamlink.action.condition`

A **Condition** is a single evaluation check that gates whether an Action (see
[Action Items](action-items.md)) is allowed to run — for example "does this variable equal a
given string" or "is the chatter subscribed." Each concrete class below extends the
`com.jopre.streamlink.action.condition.Condition` base class and represents one JSON object.
Multiple conditions can be grouped together with `ConditionList` (`conditions` + an
`orConditions` flag selecting AND vs. OR evaluation across the group).

Enums referenced by these classes are documented separately on the
[Condition Enums](condition-enums.md) page and linked from the relevant field below.

## How a Condition is deserialized

`ConditionItemDeserializer` reads the `type` field of each JSON object, maps it to a
`ConditionType` constant, and deserializes the object into the matching class listed in the
table below.

| `type` JSON value | Condition Class |
|---|---|
| `string-compare` | [`StringCompareCondition`](#stringcomparecondition) |
| `integer-numeric-condition` | [`IntegerNumericCondition`](#integernumericcondition) |
| `decimal-numeric-condition` | [`DecimalNumericCondition`](#decimalnumericcondition) |
| `chat-user-name` | [`UserNameCondition`](#usernamecondition) |
| `user-subscribe` | [`UserSubscribeCondition`](#usersubscribecondition) |
| `boolean-condition` | [`BooleanCompareCondition`](#booleancomparecondition) |

> Note: there is no fallback class here — see the caution under
> [`ConditionType`](condition-enums.md#conditiontype) on the enums page.

## Common Fields (inherited from `Condition`)

Every Condition below inherits these two fields from the `Condition` base class, in addition to
whatever fields are listed in its own section.

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `type` | `type` | [`ConditionType`](condition-enums.md#conditiontype) | _TODO: description_ |
| `variableName` | `variableName` | String | _TODO: description_ |

---

## `StringCompareCondition`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `variableValue` | `variableValue` | String | _TODO: description_ |
| `condMethod` | `condMethod` | [`ConditionCompareMethod`](condition-enums.md#conditioncomparemethod) | _TODO: description_ |

**Sample JSON**

```json
{
  "type": "string-compare",
  "variableName": "event.user-name",
  "variableValue": "shadowfax",
  "condMethod": "equal"
}
```

---

## `IntegerNumericCondition`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `minVal` | `minVal` | Integer | _TODO: description_ |
| `maxVal` | `maxVal` | Integer | _TODO: description_ |
| `useRange` | `useRange` | Boolean | _TODO: description_ (defaults to `false` when omitted) |
| `equalVal` | `equalVal` | Integer | _TODO: description_ |

> Based on the class comment on the sibling `DecimalNumericCondition` class: when `useRange` is
> `true`, `minVal`/`maxVal` are used to evaluate a range; when `false`, `equalVal` is used
> instead for a direct equality check.

**Sample JSON — range check**

```json
{
  "type": "integer-numeric-condition",
  "variableName": "event.bits",
  "minVal": 100,
  "maxVal": 500,
  "useRange": true
}
```

**Sample JSON — equality check**

```json
{
  "type": "integer-numeric-condition",
  "variableName": "event.viewers",
  "useRange": false,
  "equalVal": 10
}
```

---

## `DecimalNumericCondition`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `minVal` | `minVal` | Double | _TODO: description_ |
| `maxVal` | `maxVal` | Double | _TODO: description_ |
| `useRange` | `useRange` | Boolean | _TODO: description_ (defaults to `false` when omitted) |
| `equalVal` | `equalVal` | Double | _TODO: description_ |

> Same `useRange` behavior as [`IntegerNumericCondition`](#integernumericcondition) above, just
> with `Double` values. Note the in-source comment on this class currently references
> `"type": "INTEGER_NUMERIC_CONDITION"`, which looks like a copy/paste leftover from
> `IntegerNumericCondition` — the real value for this class is `decimal-numeric-condition`.

**Sample JSON — range check**

```json
{
  "type": "decimal-numeric-condition",
  "variableName": "stream.donation-total",
  "minVal": 5.0,
  "maxVal": 50.0,
  "useRange": true
}
```

**Sample JSON — equality check**

```json
{
  "type": "decimal-numeric-condition",
  "variableName": "stream.donation-total",
  "useRange": false,
  "equalVal": 5.0
}
```

---

## `UserNameCondition`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `userName` | `userName` | String | _TODO: description_ |

**Sample JSON**

```json
{
  "type": "chat-user-name",
  "variableName": "event.user-name",
  "userName": "shadowfax"
}
```

---

## `UserSubscribeCondition`

_TODO: description_

This condition adds no fields beyond the [common fields](#common-fields-inherited-from-condition).

**Sample JSON**

```json
{
  "type": "user-subscribe",
  "variableName": "event.is-subscriber"
}
```

---

## `BooleanCompareCondition`

_TODO: description_

| Field | JSON Key | Data Type | Description |
|---|---|---|---|
| `booleanVal` | `booleanVal` | Boolean | _TODO: description_ |

**Sample JSON**

```json
{
  "type": "boolean-condition",
  "variableName": "stream.hype-train-active",
  "booleanVal": true
}
```
