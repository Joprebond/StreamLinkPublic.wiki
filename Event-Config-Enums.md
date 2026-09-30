# Event Config Enums

Companion page to [Event Configs](event-configs.md). This page documents the enum referenced by
every class in `com.jopre.streamlink.config.events.types`.

---

## `EventConfigType`

Package: `com.jopre.streamlink.config.events` · Discriminator field: `event` (present on every
Event Config — see [Event Configs → Common Fields](event-configs.md#common-fields-inherited-from-baseeventconfig))

| Constant | JSON Value | Event Config Class | Description                                                                         |
|---|---|---|-------------------------------------------------------------------------------------|
| `CHANNEL_POINT_CLAIM` | `channel_point_claim` | [`ChannelPointRedeemConfig`](event-configs.md#channelpointredeemconfig) | _Event is triggered when someone claims a channel point reward_                     |
| `CHANNEL_FOLLOW` | `channel_follow` | [`ChannelFollowEventConfig`](event-configs.md#channelfolloweventconfig) | _Event is triggered when someodne follows the channel_                              |
| `CHANNEL_SUBSCRIBE` | `channel_subscription` | [`ChannelSubscribeEventConfig`](event-configs.md#channelsubscribeeventconfig) | _Event is triggered when someone subscribes to the channel_                         |
| `CHANNEL_RAID` | `channel_raid` | [`ChannelRaidEventConfig`](event-configs.md#channelraideventconfig) | _Event is triggered when someone raids the broadcaster's channel_                   |
| `CHANNEL_CHAT` | `channel_chat` | [`ChannelChatConfig`](event-configs.md#channelchatconfig) | _Event is triggered when a chat message is sent in the broadcaster channel_         |
| `CHANNEL_BITS` | `channel_bits` | [`ChannelBitsConfig`](event-configs.md#channelbitsconfig) | _Event Is triggered when bits are used on a stream_                                 |
| `CHANNEL_HYPE_START` | `hype_train_start` | [`ChannelHypeTrainBeginConfig`](event-configs.md#channelhypetrainbeginconfig) | _Event is triggered when the hype train Kicks off_                                  |
| `CHANNEL_HYPE_END` | `hype_train_end` | [`ChannelHypeTrainEndConfig`](event-configs.md#channelhypetrainendconfig) | _Event is triggered when the hype train ends_                                       |
| `CHANNEL_HYPE_PROGRESS` | `hype_train_progress` | [`ChannelHypeTrainProgressConfig`](event-configs.md#channelhypetrainprogressconfig) | _Event is triggered when there is progress in the hype train (i.e subs, bits, etc)_ |
| `CHANNEL_SUBSCRIPTION_GIFT` | `channel_subscription_gift` | [`ChannelGiftSubConfig`](event-configs.md#channelgiftsubconfig) | _Event is triggered when Someone gifts a subscription_                              |
| `STREAM_LINK_USER_LOGIN` | `user_login` | [`StreamLinkUserAction`](event-configs.md#streamlinkuseraction) | _Event is triggered when a user logs into the game_                                 |

