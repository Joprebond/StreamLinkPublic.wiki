# Condition Enums

Companion page to [Conditions](conditions.md). This page documents every enum referenced by a
class in `com.jopre.streamlink.action.condition`.

Both enums below are annotated with Gson's `@SerializedName`, which means the **JSON value**
written in a config file can differ from the Java constant name. `ConditionCompareMethod` also
defines `alternate` values, meaning more than one JSON string deserializes to the same constant
(see below).

---

## `ConditionType`

Package: `com.jopre.streamlink.action.condition` · Discriminator field: `type` (present on every
Condition — see [Conditions → Common Fields](conditions.md#common-fields-inherited-from-condition))

| Constant | JSON Value | Condition Class | Description |
|---|---|---|---|
| `STRING_COMPARE` | `string-compare` | `StringCompareCondition` | _TODO: description_ |
| `INTEGER_NUMERIC_CONDITION` | `integer-numeric-condition` | `IntegerNumericCondition` | _TODO: description_ |
| `DECIMAL_NUMERIC_CONDITION` | `decimal-numeric-condition` | `DecimalNumericCondition` | _TODO: description_ |
| `CHAT_USER_NAME` | `chat-user-name` | `UserNameCondition` | _TODO: description_ |
| `USER_SUBSCRIBE` | `user-subscribe` | `UserSubscribeCondition` | _TODO: description_ |
| `BOOLEAN_CONDITION` | `boolean-condition` | `BooleanCompareCondition` | _TODO: description_ |
| `VARIABLE_EXISTS` | `variable-exists` | `VariableExistsCondition` | _TODO: description_ |

> Note: unlike `ActionItemDeserializer` (see [Action Items](action-items.md)), `ConditionItemDeserializer`
> has **no fallback/dummy case**. If `type` is missing or doesn't match one of the values above,
> `ConditionType.getConditionType(...)` returns `null` and the deserializer's `switch` on that
> `null` value throws a `NullPointerException` rather than degrading gracefully. Worth confirming
> whether that's intentional.

---

## `ConditionCompareMethod`

Package: `com.jopre.streamlink.action.condition` · Used by: [`StringCompareCondition`](conditions.md#stringcomparecondition) (`condMethod` field)

| Constant | Primary JSON Value | Alternate JSON Value(s) | Description |
|---|---|---|---|
| `GREATER` | `greater` | `gt` | _TODO: description_ |
| `GREATER_OR_EQUAL` | `greater-equal` | `ge` | _TODO: description_ |
| `EQUAL` | `equal` | `eq` | _TODO: description_ |
| `LESS_OR_EQUAL` | `less-equal` | `le` | _TODO: description_ |
| `LESS` | `less` | `lt` | _TODO: description_ |
| `EMPTY` | `empty` | — | _TODO: description_ |
| `NOT_EMPTY` | `not-empty` | — | _TODO: description_ |
