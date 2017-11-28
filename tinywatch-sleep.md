Welcome to the tinywatch-sleep plugin API document!

To use the tinywatch-sleep plugin:
1. Add the `tinywatch-sleep.zip` to the arduino project.
2. Include the `tinywatch-sleep.h` header file to the `tinywatch.ino` sketch.
3. Call `TinyWatchSleep::sleep(TinyScreen display)` or `TinyWatchSleep::sleep(TinyScreen display, int timeToSleep)` in the `loop` function of the `tinywatch.ino` sketch.

### void TinyWatchSleep::sleep(TinyScreen display)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will put the tinywatch to sleep (turn off the display) after 5 seconds of no interaction.

### void TinyWatchSleep::sleep(TinyScreen display, int timeToSleep)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h). The `timeToSleep` parameter is used to quantify the amount of time the tinywatch will wait until sleep.  This function will put the tinywatch to sleep (turn off the display) after `timeToSleep` seconds of no interaction.


