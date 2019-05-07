## DMs [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/user#get-user-dms)

Returns a list of DM channel objects. For bots, this is no longer a supported method of getting recent DMs, and will return an empty array.

```PHP
// Example 1 (@me)
$discord->users->dms();
// Example 2 (user.id and oAuth2 Token needed)
$discord->users->channels("USER_ID", "AUTH_TOKEN");
```

***

## edit [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/user#modify-current-user)

Modify the requester's user account settings. Returns a user object on success.

```PHP
$params = array( "username" => "Your New Nickname" );
$discord->users->edit($params);
```

***

## get [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/user#get-user)

Returns a user object for a given user ID.

```PHP
// Example 1 (Get @me)
$discord->users->me();
// Example 2 (Get User Public informations)
$discord->users->get("USER_ID");
// Example 3 (Get User Scope Informations)
$discord->users->get("USER_ID", "AUTH_TOKEN");
```

***

## guilds [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/user#get-current-user-guilds)

Returns a list of partial guild objects the current user is a member of. Requires the guilds OAuth2 scope.

```PHP
// Example 1 (Get my Guilds)
$discord->users->guilds();
// Example 2 (Get User Guilds)
$discord->users->get("USER_ID", "AUTH_TOKEN);
```

***

## leaveGuild [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/resources/user#leave-guild)

Leave a guild. Returns a 204 empty response on success.

```PHP
$discord->users->leaveGuild("GUILD_ID");
```