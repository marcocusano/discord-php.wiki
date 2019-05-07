## applicationIcon [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get Application Icon

```PHP
$discord->medias->applicationIcon("APPLICATION_ID", "ICON_NAME");
```

***

## assets [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get Application Assets

```PHP
$discord->medias->assets("APPLICATION_ID", "ASSET_NAME");
```

***

## emoji [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get Emoji Icon

```PHP
$discord->medias->applicationIcon("EMOJI_ID");
```

***

## guildBanner [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get [Guild](/marcocusano/discord-php/wiki/guilds) Banner

```PHP
$guild = $discord->guilds->get("GUILD_ID");
$discord->medias->guildBanner($guild->id, $guild->banner);
```

***

## guildIcon [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get [Guild](/marcocusano/discord-php/wiki/guilds) Icon

```PHP
$guild = $discord->guilds->get("GUILD_ID");
$discord->medias->guildBanner($guild->id, $guild->icon);
```

***

## guildSplash [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get [Guild](/marcocusano/discord-php/wiki/guilds) Splash

```PHP
$guild = $discord->guilds->get("GUILD_ID");
$discord->medias->guildBanner($guild->id, $guild->splash);
```

***

## userAvatar [![external-link](https://www.syglob.com/api/4.0/images/discord/external_link.png)](https://discordapp.com/developers/docs/reference#image-formatting-cdn-endpoints)

Get [User](/marcocusano/discord-php/wiki/users) Avatar

```PHP
$user = $discord->users->get("USER_ID");
$discord->medias->guildBanner($user->id, $user->avatar);
```

***

## randomAvatar

Get Random Avatar

```PHP
// Example 1 (Get a random Avatar)
$avatar = $discord->medias->randomAvatar();
// Example 2 (Force a background Avatar color)
$index = 2;
$avatar = $discord->medias->randomAvatar($index);
```

List Colors and indexes *(default = 0 | green = 1 | red = 2 | yellow = 3)*
```JSON
["default", "green", "red", "yellow"]
```