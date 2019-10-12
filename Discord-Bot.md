There's a custom [Discord](http://discordapp.com) bot which can join your voice channel and play sound bytes through Discord!

## Initial Setup
0. Ensure you've correctly [set up the app](https://github.com/MrBean355/admiralbulldog-sounds/wiki/Installation) to play sounds.
1. Invite the bot to your Discord server: [click me](https://discordapp.com/api/oauth2/authorize?client_id=602822492695953491&scope=bot&permissions=1)
2. Once you can see that the bot has joined, type the `!magic` command in a Discord text channel. Make sure the bot has the correct permissions to be able to read & send messages!
3. The bot will send you a private message with your magic token. Copy this now. Don't give this out to other people!
4. Open the app and click "Discord bot".
5. Tick the box to enable the bot, and paste your magic token in the text box.
6. Click "Save" and you're good to go!

![](https://raw.githubusercontent.com/MrBean355/admiralbulldog-sounds/master/docs/bot_settings.png)

## Bot Usage
1. Once you've completed the set up (above), join a voice channel in your Discord server.
2. Type the `!roons` command in a text channel (make sure the bot has the permission to read & send messages).
3. The bot should join your voice channel if everything went well.
4. In the app, click "Discord bot" and then the "Test" button.
5. If everything's working, you should hear the bot play a random sound.
6. Next you need to decide which sound events to play through Discord (for example, the bounty runes sound event).
7. Click the "Change sounds" button, then the cog icon for a sound event.
8. Tick the "Play through Discord" check box.
9. Click "Save".

## Available Commands
- `!help` - provides a link to this web page
- `!roons` - join your current voice channel
- `!seeya` - leave the current voice channel
- `!magic` - private message you with your magic token
- `!volume` - check the bot's current volume
- `!volume {value}` - set the bot's volume (e.g. `!volume 50`), min is `0`, max is `100`, default is `35`

## Bugs
If you encounter any issues, please file a bug at the "Issues" tab above!

## Troubleshooting
If you aren't hearing the sound effect in Discord, there are a few things to try:

#### Bot Offline In Discord
This might mean that it is offline for maintenance. Check back a bit later and hopefully it will be online again.

Please log an issue (on the "Issues" tab above) if the bot is down for an extended period of time.

#### Bot Not Replying
If the bot isn't replying to your commands, make sure that it has the correct Discord permissions to be able to **view and send** messages in your text channel.

#### Bot Not Joining Voice Channel

If the bot is replying but not joining the voice channel, make sure that it has the correct Discord permissions to be able to **join and speak** in your voice channel.

#### Sound Effect Not Playing
- Make sure the bot is actually in your current voice channel (use the `!roons` command).
- Make sure your magic token that you pasted into the app is correct. You will get a different token if you are interacting with the bot from a different Discord server.

#### Something else?
Carefully run through the setup instructions again.
 
If you are still having no luck, please contact me using the given [contact details](https://github.com/MrBean355/admiralbulldog-sounds/wiki/Help).