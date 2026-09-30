# Event Configs

Source package: `com.jopre.streamlink.config.events.types`

An **Event Config** is one entry in a provider's configured event list — it says "when this
Twitch (or StreamLink-native) event fires, run these named actions." Each concrete class below
extends `com.jopre.streamlink.config.events.BaseEventConfig` and represents one JSON object.
Event Configs for a given provider are grouped by `ProviderEventList` (`provider` +
`eventConfigList`), and one or more providers are grouped by `EventConfigList`
(`providerEvents`).

Each entry in an Event Config's `actions` list is presumed to reference an Action by name/id
(see [Action Items](action-items) for what an Action ultimately runs, and
[Conditions](conditions) for how an Action can be gated).

The enum referenced by these classes is documented separately on the
[Event Config Enums](event-config-enums) page and linked from the relevant field below.

## How an Event Config is deserialized

`EventConfigDeserializer` reads the `event` field of each JSON object, maps it to an
`EventConfigType` constant, and deserializes the object into the matching class listed in the
table below.

| `event` JSON value | Event Config Class |
|---|---|
| `channel_point_claim` | [`ChannelPointRedeemConfig`](#channelpointredeemconfig) |
| `channel_follow` | [`ChannelFollowEventConfig`](#channelfolloweventconfig) |
| `channel_subscription` | [`ChannelSubscribeEventConfig`](#channelsubscribeeventconfig) |
| `channel_raid` | [`ChannelRaidEventConfig`](#channelraideventconfig) |
| `channel_chat` | [`ChannelChatConfig`](#channelchatconfig) |
| `channel_bits` | [`ChannelBitsConfig`](#channelbitsconfig) |
| `hype_train_start` | [`ChannelHypeTrainBeginConfig`](#channelhypetrainbeginconfig) |
| `hype_train_end` | [`ChannelHypeTrainEndConfig`](#channelhypetrainendconfig) |
| `hype_train_progress` | [`ChannelHypeTrainProgressConfig`](#channelhypetrainprogressconfig) |
| `channel_subscription_gift` | [`ChannelGiftSubConfig`](#channelgiftsubconfig) |
| `user_login` | [`StreamLinkUserAction`](#streamlinkuseraction) |
| `user_logout` | _none — see note on the enums page_ |

> Note: an unrecognized `event` value throws an `IllegalArgumentException`. A recognized value
> with no matching `case` (currently only `user_logout`) instead falls through to `null` — see
> the caution under [`EventConfigType`](event-config-enums#eventconfigtype) on the enums page.

## Common Fields (inherited from `BaseEventConfig`)

Every Event Config below inherits these two fields from the `BaseEventConfig` base class, in
addition to whatever fields are listed in its own section.

| Field | JSON Key | Data Type | Description                                      |
|---|---|---|--------------------------------------------------|
| `event` | `event` | [`EventConfigType`](event-config-enums#eventconfigtype) | _The Type of Event that occurred_                |
| `actions` | `actions` | List of String | _What actions to perform when this event occurs_ |

---

## `ChannelBitsConfig`

_This Configuration Element is to define what actions to occur when bits are sent in the broad caster's channel_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "channel_bits",
  "actions": ["celebrate-bits-cheer"]
}
```

---

## `ChannelChatConfig`

_This Configuration element is to define what happens when a chat message comes in the broad caster's channel_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "channel_chat",
  "actions": ["handle-chat-command"]
}
```

---

## `ChannelFollowEventConfig`

_This configuration element is to define what happens when a follow event occurs_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "channel_follow",
  "actions": ["announce-new-follower"]
}
```

---

## `ChannelGiftSubConfig`

_This Element is to define what happens when a gift subscription event occurs_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "channel_subscription_gift",
  "actions": ["announce-gift-sub"]
}
```

---

## `ChannelHypeTrainBeginConfig`

_This configuration element defines what actions occur when a hype train begins_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "hype_train_start",
  "actions": ["hype-train-start-effects"]
}
```

---

## `ChannelHypeTrainEndConfig`

_This configuration element defines what actions occur when a hype train ends_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "hype_train_end",
  "actions": ["hype-train-end-effects"]
}
```

---

## `ChannelHypeTrainProgressConfig`

_This configuration element defines what actions occur when the completion percentage goes up in a hype train level_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "hype_train_progress",
  "actions": ["hype-train-progress-effects"]
}
```

---

## `ChannelPointRedeemConfig`

_This Configuraton Element defines what occurs when a channel point reward is triggered_

| Field | JSON Key | Data Type | Description                              |
|---|---|---|------------------------------------------|
| `rewardIdent` | `rewardIdent` | String | _The ID of the custom reward to bind to_ |

**Sample JSON**

```json
{
  "event": "channel_point_claim",
  "actions": ["spawn-mob-reward"],
  "rewardIdent": "spawn-zombie-reward-id"
}
```

---

## `ChannelRaidConfig`

_This configuration Element contains configuration information for when a raid occurs_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).


**Sample JSON**

```json
{
  "event": "channel_raid",
  "actions": ["announce-raid"]
}
```

---

## `ChannelRaidEventConfig`

_This Configuration Element defines what actions to execute when a raid occurs_


**Sample JSON**

```json
{
  "event": "channel_raid",
  "actions": ["announce-raid"]
}
```

---

## `ChannelSubscribeEventConfig`

_This configuration Element will define what happens when a user subscribes to the channel_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).

**Sample JSON**

```json
{
  "event": "channel_subscription",
  "actions": ["announce-subscriber"]
}
```

---

## `StreamLinkUserAction`

_This Configuration Element defines what happens when the user logs in_

This config adds no fields beyond the [common fields](#common-fields-inherited-from-baseeventconfig).
Unlike the other classes on this page, this one models a StreamLink-native event
(`user_login`) rather than a Twitch EventSub event — see also the note about
`STREAM_LINK_USER_LOGOUT` having no corresponding class, on the
[Event Config Enums](event-config-enums#eventconfigtype) page.

**Sample JSON**

```json
{
  "event": "user_login",
  "actions": ["welcome-back-message"]
}
```
