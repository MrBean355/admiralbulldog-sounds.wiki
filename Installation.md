#### Requirements
The app can theoretically run on all operating systems (Windows, Mac & Linux). You'll need to have [Java](https://www.oracle.com/technetwork/java/javase/downloads/index.html) installed on your machine. I recommend having Java 8 or higher.

#### Download
1. Download the `.jar` file for the [latest release](https://github.com/MrBean355/admiralbulldog-sounds/releases).
2. Move the downloaded file to somewhere easy to access (e.g. on your desktop).

#### Dota 2 Setup
1. Important: close Dota 2.
2. Navigate to your Dota 2 installation folder (e.g. `C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta`).
3. Within there, navigate to `game\dota\cfg\gamestate_integration` (create any folders that don't exist).
4. Create a new file called `gamestate_integration_bulldog.cfg`.
5. Open the file in a text editor.
6. Paste this content:
    ```
    "AdmiralBulldog Sounds"
    {
        "uri"           "http://localhost:12345"
        "timeout"       "5.0"
        "buffer"        "0.1"
        "throttle"      "0.1"
        "heartbeat"     "30.0"
        "data"
        {
            "provider"      "1"
            "map"           "1"
            "player"        "1"
            "hero"          "1"
            "abilities"     "1"
            "items"         "1"
        }
    }
    ```
7. Save & close the file.

#### Test Your Setup
1. Open the app by double-clicking the downloaded `.jar` file.
2. Note that a `config.json` file is created which stores your settings. If you move or delete this file, all of your settings will be lost!
3. The app will download all available PlaySounds on first launch. They will be placed inside the "sounds" folder. If you move/rename/delete this folder, all sounds will be downloaded again.
4. Open Dota 2.
5. Enter Hero Demo Mode.
6. If you see this screen, you're ready to go:<br/>
![Complete](https://i.imgur.com/8KkTp63.png)
7. You can also trigger one of the events mentioned above to hear the sound (e.g. use Smoke of Deceit). 
8. If the app doesn't show the above screen after entering Hero Demo Mode, carefully go through the setup steps again.
9. Still no luck? Check out the "Help" wiki page.