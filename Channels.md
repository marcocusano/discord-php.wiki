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
            <td colspan="2">

```PHP

$discord->channels->bulkDelete("322068213993308170");
```
</td>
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
           <td colspan="2">

```PHP

$params = array(
    "name" => "channel-name",
    "type" => 0,
);

$discord->channels->create("322068213993308170", $params);
```
</td>
        </tr>
<!-- create channel invite -->
            <tr>
                <td>createInvite</td>
                <td>Create a new invite object for the channel. Only usable for guild channels. Requires the <code>CREATE_INSTANT_INVITE</code> permission. All JSON parameters for this route are optional, however the request body is not. If you are not sending any fields, you still have to send an empty JSON object ({}). Returns an invite object.</td>
                <td>
                    <code>$channelID</code> (Number)
                    <br>
                    <br>
                    <code><a href="https://discordapp.com/developers/docs/resources/channel#get-channel-invites" target="_blank">$params</a></code> (Array)
                </td>
            </tr>
            <tr>
                <td><b>Usage:</b></td>
                <td colspan="2">

```PHP
$params = array(
    "max_age" => 0,
    "unique" => true, 
);

 $discord->channels->createInvite("322068213993308170", $params);
 ```
</td></tr>
<!-- create message -->
            <tr>
                <td>createMessage</td>
                <td>Post a message to a guild text or DM channel. If operating on a guild channel, this endpoint requires the <code>SEND_MESSAGES</code> permission to be present on the current user. If the tts field is set to true, the <code>SEND_TTS_MESSAGES<code> permission is required for the message to be spoken. Returns a message object.</td>
                <td>
                    <code>$channelID</code> (Number)
                    <br>
                    <br>
                    <code><a href="https://discordapp.com/developers/docs/resources/channel#create-message" target="_blank">$params</a></code> (Array)
                </td>
            </tr>
            <tr>
                <td><b>Usage:</b></td>
                <td colspan="2">

```PHP

$params = array("content" => "You channel message, can be also an `embed`.",);

$discord->channels->createMessage("322068213993308170", $params);
// This one will produce the same result:
// $discord->channels->send("322068213993308170", $params);
```
</td></tr>
<!-- delete channel -->
            <tr>
                <td>delete</td>
                <td>Delete a channel, or close a private message. Requires the <code>MANAGE_CHANNELS</code> permission for the guild. Deleting a category does not delete its child channels; they will have their parent_id removed and a Channel Update Gateway event will fire for each of them. Returns a channel object on success.</td>
                <td>
                    <code>$channelID</code> (Number)
                </td>
            </tr>
            <tr>
                <td><b>Usage:</b></td>
                <td colspan="2">

```PHP
                    
$discord->channels->delete("322068213993308170");
```
</td></tr>
      </tbody>
   </table>
</div>