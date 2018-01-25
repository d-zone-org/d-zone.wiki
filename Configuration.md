#### Configuration Files
* [Discord](#discord)
* [Socket](#socket)
* [Misc](#misc)

***

# Discord
`discord-config.json`  
Changes to this file do not require running `build` again
## Sample
```json
{
  "token": "aT4SfVx09_44i9obsw34gJ.45zxjg_JEDOR_n-mgROER-IEri9obsw3",
  "servers": [
    {
      "id": "1234567891234567",
      "default": true,
      "ignoreChannels": ["members-Only","testing"]
    }
  ]
}
```
## Properties
* `token` _string, required_ - Your bot's token, found [here](https://discordapp.com/developers/applications/me)
* `servers` _array, required_ - An array of [server objects](#server-object) to make accessible to D-Zone. Your bot must already be in these servers.

### Server object
* `id` _string, required_ - The snowflake ID of the server. This can be found in Discord under *Server Settings > Widget*
* `default` _boolean, required once_ - This property must exist and equal `true` for exactly **one** server in your `servers` array. It determines which server comes up by default for a new visitor.
* `password` _string, optional_ - Adding this property will prompt the user for a password when connecting
* `ignoreChannels` _array, optional_ - Ignore messages in these channels. You can use channel IDs or names. Can **not** be used together with `listenChannels`
* `listenChannels` _array, optional_ - Listen to messages only in these channels. You can use channel IDs or names. Can **not** be used together with `ignoreChannels`
* `ignoreUsers` _array, optional_ - Ignore messages from these users. User IDs must be used.
* `alias` _string, optional_ - Change the name of your server as it appears in D-Zone

# Socket
`socket-config.json`
Changes to this file require running `build` again and re-uploading `bundle.js`
## Sample
```json
{
  "address": "192.168.0.1",
  "port": "3000"
}
```
## Properties
* `address` _string, required_ - The IP of the server or computer that is running `npm start`. This must be an external IP if your D-Zone is to be viewed by the rest of the internet, or any computer outside of the server's local network
* `port` _string, required_ - The port number for the websocket to run on. This port must not be in use by any other application, and must be accessible from outside traffic (check port-forwarding on your router). It is recommended that you use a number above 3000 to avoid reserved ports.

# Misc
`misc-config.json`
