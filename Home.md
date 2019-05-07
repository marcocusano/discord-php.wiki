# Introduction
You’ve found the **Discord PHP lib** Documentation! This page is dedicated to showing you all the ways that you can use Discord to make cool stuff through a web page. Whether you’re looking to create awesome bots for your community, empower your applications with this Lib.

If you are looking for a first configuration, you must [click here](https://github.com/marcocusano/discord-php).

# Legal
This library has been developed with the sole purpose of simplifying all website and web application developers who wish to connect to Discord and who use PHP as a programming language.
**Everything to support the [Wumpus](https://discordapp.com)!**

# References
You will never need to specify endpoints, you will only need to call the necessary functions to get all the information you need, sometimes passing parameters, others cuddling a Wumpus puppy ... Be careful! Don't touch his tail, he might run away!

# Resources
Let's start coding, I know, You are more excited than me!

### Channels
#### Use `$discord->channels`
<div align="center">
   <table align="center">
      <thead>
         <th>Function</th>
         <th>Description</th>
         <th>Parameters</th>
      </thead>
      <tbody>
         <!-- bulkDelete -->
         <tr>
            <td>bulkDelete</td>
            <td>Delete multiple messages in a single request. This endpoint can only be used on guild channels and requires the <code>MANAGE_MESSAGES</code> permission. Returns a 204 empty response on success. Fires multiple Message Delete Gateway events.</td>
            <td><code>$channelID</code> (Number)</td>
         </tr>
         <tr>
            <td><b>Usage:</b></td>
            <td colspan="2"><code>$discord->channels-><strong>bulkDelete("322068213993308170")</strong>;</code></td>
         </tr>
        <!-- create -->
        <tr>
           <td>create</td>
           <td>Create a new channel object for the guild. Requires the <code>MANAGE_CHANNELS</code> permission. Returns the new channel object on success.</td>
           <td>
               <code>$guildID</code> (Number)<br><br>
               <code><a href="https://discordapp.com/developers/docs/resources/guild#create-guild-channel" target="_blank">$params</a></code> (Array)
           </td>
        </tr>
        <tr>
           <td><b>Usage:</b></td>
           <td colspan="2"><code>$discord->channels-><strong>create("322068213993308170", array("name" => "channel-name"))</strong>;</code></td>
        </tr>
      </tbody>
   </table>
</div>

### Guilds

### Invites

### Medias

### oAuth2

### Users

### WebHooks
Currently under development