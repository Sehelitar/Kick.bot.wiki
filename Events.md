# Triggers List

Here you can find a list of all the events supported by this extension.

All events generated will have these default arguments set :

| Argument | Type | Value |
| :------- | :--- | :---- |
| eventSource | string | Always set to ``kick`` for Kick events. |
| fromKick | bool | Always set to ``true`` for Kick events. |

## Channel

### Follow

A user followed your channel.

| Argument | Type | Always set | Value |
| :------- | :--- | :------- | :---- |
| user | string | Yes | Display name of the new follower. |
| userName | string | Yes | User slug of the new follower. |
| userId | string | Yes | User ID of the new follower. |
| userType | string | Yes | Always set to ``kick`` |
| isSubscribed | bool | Yes | Indicates whether the user is currently subscribed to the channel. |
| isModerator | bool | Yes | Indicates whether the user is a moderator of the channel. |
| isVip | bool | Yes | Indicates whether the user is a VIP of the channel. |

## Chat

### Chat Message

A chatter sent a message in your chatroom.

| Argument | Type | Always set | Value |
| :------- | :--- | :------- | :---- |
| user | string | Yes | Display name of the new follower. |
| userName | string | Yes | User slug of the new follower. |
| userId | string | Yes | User ID of the new follower. |
| userType | string | Yes | Always set to ``kick``. |
| isSubscribed | bool | Yes | Indicates whether the user is currently subscribed to the channel. |
| isModerator | bool | Yes | Indicates whether the user is a moderator of the channel. |
| isVip | bool | Yes | Indicates whether the user is a VIP of the channel. |
| msgId | string | Yes | Message ID. |
| chatroomId | long | Yes | Chatroom ID. |
| role | int | Yes | 0 = Viewer, 1 = VIP, 2 = Mods, 3 = Broadcaster. |
| color | string | Yes | Hexadecimal color code. |
| message | string | Yes | Message content. |
| emoteCount | int | Yes | Number of emotes in the message. |
| emotes | string | Yes | Comma separated list of message's emotes. |
| messageStripped | string | Yes | Original message without any emotes. |
| messageCheermotesStripped | string | Yes | Original message without any emotes. Cheermotes doesn't exist on Kick yet. |
| isHighlight | bool | Yes | This feature is currently unsupported on Kick, so this will always be ``false``. |
| bits | int | Yes | This feature is currently unsupported on Kick, so this will always be ``0``. |
| isAction | bool | Yes | This feature is currently unsupported on Kick, so this will always be ``false``. |
| isReply | bool | Yes | Indicates whether this message is a reply or not. |
| firstMessage | bool | Yes | This feature is currently unsupported on Kick, so this will always be ``false``. A workaround might come soon. |
| isCommand | bool | Yes | Indicates whether this message is a command (matching an existing command) or not. |

## Commands

### Chat Command (Any)

A command was triggered from chat.

| Argument | Type | Always set | Value |
| :------- | :--- | :------- | :---- |
| command | string | Yes | Command used. |
| commandId | string | Yes | Stream.bot internal command ID. |
| commandSource | string | Yes | Will always be set to ``kick`` for Kick commands.
| commandType | string | Yes | Command type will always be ``message`` |
| rawInput | string | Yes | Additional data sent with the command. |
| rawInputEscaped | string | Yes | Additional data sent with the command. |
| rawInputUrlEncoded | string | Yes | Additional data sent with the command. |
| input# | string | Yes | Argument n°# passed to the command. |
| inputEscaped# | string | Yes | Argument n°# passed to the command. |
| inputUrlEncoded# | string | Yes | Argument n°# passed to the command. |
| user | string | Yes | Display name of the new follower. |
| userName | string | Yes | User slug of the new follower. |
| userId | string | Yes | User ID of the new follower. |
| userType | string | Yes | Always set to ``kick``. |
| isSubscribed | bool | Yes | Indicates whether the user is currently subscribed to the channel. |
| isModerator | bool | Yes | Indicates whether the user is a moderator of the channel. |
| isVip | bool | Yes | Indicates whether the user is a VIP of the channel. |
| msgId | string | Yes | Message ID. |
| chatroomId | long | Yes | Chatroom ID. |
| role | int | Yes | 0 = Viewer, 1 = VIP, 2 = Mods, 3 = Broadcaster. |
| counter | int | Yes | Number of times this command have been executed. |
| userCounter | int | Yes | Number of times this particular user used this command. |

### Chat Command Cooldown (Any)

A command was triggered from chat by the command is on cooldown.

| Argument | Type | Always set | Value |
| :------- | :--- | :------- | :---- |
| command | string | Yes | Command used. |
| commandId | string | Yes | Stream.bot internal command ID. |
| commandSource | string | Yes | Will always be set to ``kick`` for Kick commands.
| commandType | string | Yes | Command type will always be ``message`` |
| user | string | Yes | Display name of the new follower. |
| userName | string | Yes | User slug of the new follower. |
| userId | string | Yes | User ID of the new follower. |
| userType | string | Yes | Always set to ``kick``. |
| isSubscribed | bool | Yes | Indicates whether the user is currently subscribed to the channel. |
| isModerator | bool | Yes | Indicates whether the user is a moderator of the channel. |
| isVip | bool | Yes | Indicates whether the user is a VIP of the channel. |
| cooldownLeft | long | Yes | Highest time left between ``globalCooldownLeft`` and ``userCooldownLeft``. |
| globalCooldownLeft | long | Yes | Global time left before the command is usable again. |
| userCooldownLeft | long | Yes | Time left before the user can use this command again. |

## Moderation

### Chat Message Deleted

### User TO

### User Banned

## Polls

### Poll Created

### Poll Updated

### Poll Completed

### Poll Cancelled

## Stream

### Stream Started

### Stream Ended

### Title/Category Changed

## Subscriptions

### Subscription

### Sub Gifts (x1)

### Sub Gifts (Multiple)

## Raid

### (Incoming) Raid