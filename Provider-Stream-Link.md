# Provider: STREAM_LINK

Source: `com.jopre.streamlink.provider.variables.StreamLinkCustomEventMap`

Unlike `TWITCH`, this provider isn't a third-party stream service — it's StreamLink's own
native event source. See [Provider Variable Mapping](Provider-Variable-Mapping) for the general,
provider-based concept this page is an instance of (`ProviderVariable`, `ProviderName`, etc).

## Events Supported by StreamLink

| Event Config Class | `event` JSON Value | `EventConfigType` |
|---|---|---|
| [`StreamLinkUserAction`](Event-Configs#streamlinkuseraction) | `user_login` | `STREAM_LINK_USER_LOGIN` |
| _none_ | `user_logout` | `STREAM_LINK_USER_LOGOUT` |

> `STREAM_LINK_USER_LOGOUT` is a recognized `EventConfigType` but has no Event Config class wired
> up in `EventConfigDeserializer` — see the note on
> [Event Config Enums → `EventConfigType`](Event-Config-Enums#eventconfigtype). It still has a
> variable list below, independent of that gap.

## The Variable Map

`streamLinkVariableMap` (also a `Map<EventConfigType, List<ProviderVariable>>`) is the
variable-list lookup for the two events above — there are no shared lists here (no
METADATA/SUBSCRIPTION/BASE_EVENT prefix like [`TWITCH`](Provider-Twitch) has), just the one list
below reused for both events.

### USER_LOGIN_LOGUT_LIST

Used for both `EventConfigType.STREAM_LINK_USER_LOGIN` (`user_login`) and
`EventConfigType.STREAM_LINK_USER_LOGOUT` (`user_logout`) — both map to the same variable list.

| Provider Variable | StreamLink Variable | Data Type |
|---|---|---|
| `Stream-link-event-player` | `stream-link-event-player` | STRING |
| `stream-link-event-event-date` | `stream-link-event-event-date` | STRING |

> Note: `Stream-link-event-player`'s provider path is capitalized inconsistently with
> `stream-link-event-event-date` right below it — looks like a possible typo worth confirming
> against the actual native event payload the two events are sourced from (see
> `com.jopre.streamlink.event.types` / `StreamLinkUserAction`), rather than an intentional
> naming distinction.

### Variable List Summary

| Event (`EventConfigType`) | Config Key | List |
|---|---|---|
| STREAM_LINK_USER_LOGIN | `user_login` | `USER_LOGIN_LOGUT_LIST` |
| STREAM_LINK_USER_LOGOUT | `user_logout` | `USER_LOGIN_LOGUT_LIST` |
