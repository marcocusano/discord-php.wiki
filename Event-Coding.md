## Managing an Event

#### STEP #1 - Select your file
- Choose a file present in `/custom/events/<filename>.php`
- `<filename>` is the name of the file called for each event as described [here](/marcocusano/discord-php/wiki/events)

#### STEP #2 - Write your code
Let's take as an example that you wanted to execute code when a user of your server sends a message:
- **Key:** `MESSAGE_CREATE`
- **Filename:** `/custom/events/MessageCreate.php`
```HTML
<?php
    // Write here your custom code
?>
```

***

## Event inner Payloads
Almost all Events return a `$payload`, an **object** from which that particular event started. For example when a User create a message will be activate the `MESSAGE_CREATE` event with a **message object** that we call `$payload` which contain [this information](https://discordapp.com/developers/docs/resources/channel#message-object). What returns is exactly the object we receive when we perform `$discord->guilds->message("GUILD_ID", "MESSAGE_ID");`.

###### Global Payloads
| Event | Payload | Event | Payload
| ----- | ----- | ----- | ----- |
`PRESENCE_UPDATE` | [Presence Update Object](https://discordapp.com/developers/docs/topics/gateway#presence-update-presence-update-event-fields) | `TYPING_START` | [Typing Object](https://discordapp.com/developers/docs/topics/gateway#typing-start-typing-start-event-fields) |
| `USER_UPDATE` | [User Object](https://discordapp.com/developers/docs/resources/user#user-object) | `VOICE_STATE_UPDATE` | [Voice State Object](https://discordapp.com/developers/docs/topics/gateway#update-voice-state) |
| `VOICE_SERVER_UPDATE` | [Voice Server Object](https://discordapp.com/developers/docs/topics/gateway#voice-server-update) 

###### Channel Payloads
| Event | Payload | Event | Payload
| ----- | ----- | ----- | ----- |
| `CHANNEL_CREATE` | [Channel Object](https://discordapp.com/developers/docs/resources/channel#channel-object) | `CHANNEL_UPDATE` | [Channel Object](https://discordapp.com/developers/docs/resources/channel#channel-object) 
| `CHANNEL_DELETE` | [Channel Object](https://discordapp.com/developers/docs/resources/channel#channel-object) |

###### Guild Payloads
| Event | Payload | Event | Payload
| ----- | ----- | ----- | ----- |
| `GUILD_CREATE` | [Guild Object](https://discordapp.com/developers/docs/resources/guild#guild-object) | `GUILD_UPDATE` | [Guild Object](https://discordapp.com/developers/docs/resources/guild#guild-object)
| `GUILD_DELETE` | [Guild Object](https://discordapp.com/developers/docs/resources/guild#guild-object) | `GUILD_BAN_ADD` | [Guild Ban Object](https://discordapp.com/developers/docs/topics/gateway#guild-ban-add)
| `GUILD_BAN_REMOVE` | [Guild Ban Object](https://discordapp.com/developers/docs/topics/gateway#guild-ban-remove) | `GUILD_MEMBER_ADD` | [Guild Member Object](https://discordapp.com/developers/docs/resources/guild#guild-member-object)
| `GUILD_MEMBER_REMOVE` | [Guild Member Object](https://discordapp.com/developers/docs/resources/guild#guild-member-object) | `GUILD_MEMBER_UPDATE` | [Guild Member Object](https://discordapp.com/developers/docs/resources/guild#guild-member-object)
| `GUILD_ROLE_CREATE` | [Guild Role Object](https://discordapp.com/developers/docs/topics/gateway#guild-role-create) | `GUILD_ROLE_UPDATE` | [Guild Role Object](https://discordapp.com/developers/docs/topics/gateway#guild-role-update)
| `GUILD_ROLE_DELETE` | [Guild Role Object](https://discordapp.com/developers/docs/topics/gateway#guild-role-delete)

###### Message Payloads
| Event | Payload | Event | Payload
| ----- | ----- | ----- | ----- |
| `MESSAGE_CREATE` | [Guild Message Object](https://discordapp.com/developers/docs/resources/channel#message-object) | `MESSAGE_UPDATE` | [Guild Message Object](https://discordapp.com/developers/docs/resources/channel#message-object)
| `MESSAGE_DELETE` | [Message Object](https://discordapp.com/developers/docs/topics/gateway#message-delete) | `MESSAGE_DELETE` | [Array of Messages Object](https://discordapp.com/developers/docs/topics/gateway#message-delete-bulk-message-delete-bulk-event-fields)