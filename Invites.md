## create [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/channel#create-channel-invite)

Create a new invite object for the channel. Only usable for guild channels. Requires the `CREATE_INSTANT_INVITE` permission. All JSON parameters for this route are optional, however the request body is not. If you are not sending any fields, you still have to send an empty JSON object ({}). Returns an invite object.

```PHP
$params = array(
    "max_age" => 0,
    "unique" => true
);
$discord->channels->createInvite("CHANNEL_ID", $params);
```

***

## get [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/invite#get-invite)

Returns an invite object for the given code.

```PHP
$discord->invites->get("INVITATION_CODE");
```
`INVITATION_CODE` param must be in the following format: `123AbcD` - `VanityURL`

***

## delete [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/invite#delete-invite)

Delete an invite. Requires the `MANAGE_CHANNELS` permission on the channel this invite belongs to, or `MANAGE_GUILD` to remove any invite across the guild. Returns an invite object on success.

```PHP
$discord->invites->delete("INVITATION_CODE");
```
`INVITATION_CODE` param must be in the following format: `123AbcD`