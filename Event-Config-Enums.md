# Event Config Enums

Companion page to [Event Configs](event-configs.md). This page documents the enum referenced by
every class in `com.jopre.streamlink.config.events.types`.

---

## `EventConfigType`

Package: `com.jopre.streamlink.config.events` · Discriminator field: `event` (present on every
Event Config — see [Event Configs → Common Fields](event-configs.md#common-fields-inherited-from-baseeventconfig))

| Constant | JSON Value | Event Config Class | Description |
|---|---|---|---|
| `CHANNEL_POINT_CLAIM` | `channel_point_claim` | [`ChannelPointRedeemConfig`](event-configs.md#channelpointredeemconfig) | _TODO: description_ |
| `CHANNEL_FOLLOW` | `channel_follow` | [`ChannelFollowEventConfig`](event-configs.md#channelfolloweventconfig) | _TODO: description_ |
| `CHANNEL_SUBSCRIBE` | `channel_subscription` | [`ChannelSubscribeEventConfig`](event-configs.md#channelsubscribeeventconfig) | _TODO: description_ |
| `CHANNEL_RAID` | `channel_raid` | [`ChannelRaidEventConfig`](event-configs.md#channelraideventconfig) | _TODO: description_ |
| `CHANNEL_CHAT` | `channel_chat` | [`ChannelChatConfig`](event-configs.md#channelchatconfig) | _TODO: description_ |
| `CHANNEL_BITS` | `channel_bits` | [`ChannelBitsConfig`](event-configs.md#channelbitsconfig) | _TODO: description_ |
| `CHANNEL_HYPE_START` | `hype_train_start` | [`ChannelHypeTrainBeginConfig`](event-configs.md#channelhypetrainbeginconfig) | _TODO: description_ |
| `CHANNEL_HYPE_END` | `hype_train_end` | [`ChannelHypeTrainEndConfig`](event-configs.md#channelhypetrainendconfig) | _TODO: description_ |
| `CHANNEL_HYPE_PROGRESS` | `hype_train_progress` | [`ChannelHypeTrainProgressConfig`](event-configs.md#channelhypetrainprogressconfig) | _TODO: description_ |
| `CHANNEL_SUBSCRIPTION_GIFT` | `channel_subscription_gift` | [`ChannelGiftSubConfig`](event-configs.md#channelgiftsubconfig) | _TODO: description_ |
| `STREAM_LINK_USER_LOGIN` | `user_login` | [`StreamLinkUserAction`](event-configs.md#streamlinkuseraction) | _TODO: description_ |

