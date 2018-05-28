# How to use
1) Download the OsuBot.exe on release page. (https://github.com/CookieHoodie/OsuBot/releases)

2) Drag it to the folder of your choice.

3) Start your osu! client and then start the OsuBot.

4) For first time run, you'll be prompted to initialize settings. Just follow the instructions appear.

5) Choose the bot you want (Auto/Autopilot/Relax).

6) Choose the mod you want (HR/DT/HR DT).

7) Start a map while the screen is showing "Waiting for beatmap..." to start the bot.

8) If you wanna change the settings, press shift + c while the screen is showing "Waiting for beatmap" or while the map is playing.

9) If you download a newer version, delete both old exe and config.txt just to be safe.

#### Extra: If you really decide to use this to cheat, change the exe to another name to reduce the chance of getting detected.


# Known issues
* This works well with fast computer. If you have a slow computer (like I do) you might encounter misses and 100s. The performance also depends on your graphics card – it can only work decently on my friend's Mac with Windows 

* The bot is likely to behave abnormally (or even crash) for those (super) weird unranked and loved maps, and even weird ranked map like this one https://osu.ppy.sh/beatmapsets/1785#osu/21010 .

* There might be problems if your system is not in English or the path to your osu!.exe contains non-English characters. I got really annoyed when dealing with that so I just assume that's not the case. This also doesn't work if you choose Unicode instead of English in your osu setting.

* Sometimes, the cursor position does not sync with the osu! client screen for some reasons. If that happens, try to restart the program (and also osu! client if the problem persists).

* If signature scanning during initialization takes too long to finish (say more than 30s), you might need to restart your osu! client and try again.

* In osu!, use **Stable** release instead of **Cutting Edge or Beta** releases as they are known to cause unknown behaviour. 

# Debug
* If there's error showing "[NAME].dll is missing" during first launch, go to https://www.microsoft.com/en-my/download/details.aspx?id=48145 and download the x86 version (Visual c++ 2015 redistributable x86).

* If you messed up any settings, delete the config.txt created in the same directory with the OsuBot.exe and restart the bot. 

* If you find the timing of the bots are not synced, try to go to settings (shift + c after choosing bot and mods) and change the constants to modify the offsets.

* If you find the cursor movement is obviously lagging behind, go to settings and increase the constant MIN_WAIT_DURATION by 1 each time until the bot is stable. It is not recommended to use value greater than 5 as the bot will start to behave a bit or totally off.

* If you see error "invalid unordered_map<K, T> key" occuring, it indicates the beatmap being played is either unranked (or loved) or super weird map. Playing new beatmaps which are downloaded after the osu! game client is launched WILL also cause this error. In this case, restart the osu! game client.

* If the cursor won't move at all, make sure raw input is disabled.


# Tricks
* You can try to change the CLICK_OFFSET to a negative value, say -25, and SLIDER_DURATION_OFFSET to the positive of that value (in this case 25) to get 100 or 50 hits on circles.

* Using small, negative value of CLICK_OFFSET may help to reduce 100s.

* For autopilot and relax, experiment with different values of CLICK_OFFSET and SLIDER_DURATION_OFFSET to suit your preference.

* For auto and relax, you can change CLICK_OFFSET_DEVIATION to make the play more realistic - it alters unstable rate.

# User must-know settings in Config.txt (all values except LEFT & RIGHT keys are in milliseconds)
* OSUROOTPATH - The fullpath to your osu!.exe folder (This is not shown in the console and only set during the first launch)

* LEFT_KEY - The 'left click' setting in your game, which is the key you use on keyboard to hit the circles

* RIGHT_KEY - I don't think I need to explain this anymore

* CLICK_OFFSET - Determine when the bot should hit the circles, which can be -ve or +ve (default is 0)

* CLICK_OFFSET_DEVIATION - Generate random number in range of the value specified to change the CLICK_OFFSET so that it looks more realistic. Only applicable to Auto and Relax (Default is 0).

* SLIDER_DURATION_OFFSET - Determine the duration moving along a slider. Usually this is only changed to deal with faulty timing. Can be -ve or +ve (default is 0).

* RPM - Determine the speed of spinning a spinner, which can be different on different computers, depending on the processing speed (default is 400)

* CIRCLE_SLEEPTIME - A seldom changed value which can be experimented with if the timing is faulty (default is 10)

* MIN_WAIT_DURATION - An IMPORTANT setting which deals with cursor lag. Basically smaller values give better aim but might cause lag. See Debug section for more details (Default is 1).

