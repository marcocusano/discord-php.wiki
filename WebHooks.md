## channel [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#get-channel-webhooks)

Returns a list of channel webhook objects. Requires the `MANAGE_WEBHOOKS` permission.

```PHP
$discord->webhooks->channel("CHANNEL_ID");
```

***

## create [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#create-webhook)

Create a new webhook. Requires the `MANAGE_WEBHOOKS` permission. Returns a webhook object on success.

```PHP
$scope = "channel"; // or "guild"
$params = array( "name" => "WebHookName" );
$discord->webhooks->create($scope, $params);
```

***

## delete [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#delete-webhook)

Delete a webhook permanently. User must be owner. Returns a 204 NO CONTENT response on success.

```PHP
$discord->webhooks->delete("WEBHOOK_ID");
```

***

## edit [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#modify-webhook)

Modify a webhook. Requires the `MANAGE_WEBHOOKS` permission. Returns the updated webhook object on success.

```PHP
$params = array( "name" => "NewWebHookName" );
$discord->webhooks->edit("WEBHOOK_ID", $params);
```

***

## execute (alpha) [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#execute-webhook)

This endpoint supports both JSON and form data bodies. It does require multipart/form-data requests instead of the normal JSON request type when uploading files. Make sure you set your Content-Type to multipart/form-data if you're doing that. Note that in that case, the embeds field cannot be used, but you can pass an url-encoded JSON body as a form value for payload_json.

```PHP
$discord->webhooks->execute("WEBHOOK_ID", "WEBHOOK_TOKEN");
```

***

## get [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#get-webhook)

Returns the new webhook object for the given id.

```PHP
$discord->webhooks->get("WEBHOOK_ID");
```

***

## guild [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/webhook#get-webhook)

Returns a list of guild webhook objects. Requires the `MANAGE_WEBHOOKS` permission.

```PHP
$discord->webhooks->guild("GUILD_ID");
```