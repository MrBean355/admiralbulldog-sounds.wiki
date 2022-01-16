Since a patch on [14 January 2022](https://www.reddit.com/r/DotA2/comments/s46mj8/dota_2_update_for_11422_11522_utc/), the only way to enable Dota mods is to add a Dota 2 launch option through Steam. For now, this must be done manually.
1. Open the Steam desktop app.
2. Right-click on Dota 2 and click `Properties`.
3. Click `GENERAL` on the left-hand side.
4. In the `LAUNCH OPTIONS` text box, add this: `-language bulldog`.
    1. If there is already text in the box, add a space before adding the new text. For example: `-dx11 -novid -language bulldog`
5. To disable the mods, simply remove the `-language bulldog` launch option.

![Launch options screenshot](https://i.imgur.com/c1EnupO.png)

#### ⚠️ Warning
If you have already added a `-language` option in the past, it may not work if you also add one for the Bulldog mods.

#### ℹ️ Note
When you open Settings inside Dota 2 and open the Audio Settings, you will see the below popup. It is a side-effect of using the launch option to enable mods. You don't need to worry about this message.

![Audio settings warning screenshot](https://i.imgur.com/ITQOQkt.png)