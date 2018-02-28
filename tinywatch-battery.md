Welcome to the tinywatch-battery plugin API document!

To use the tinywatch-battery plugin:
1. Add the `tinywatch-battery.zip` to the arduino project.
2. Include the `tinywatch-battery.h` header file to the `tinywatch.ino` sketch.
3. Call `TinyWatchBattery::drawBatteryLevel(TinyScreen display)` or `TinyWatchBattery::drawBatteryLevel(TinyScreen display, int x, int y, int height, int width)` in the `loop` function of the `tinywatch.ino` sketch.

### void TinyWatchBattery::drawBatteryLevel(TinyScreen display)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw a battery level bar at coordinates (62,2) with a width of 26 and a height of 2 pixels.

### void TinyWatchBattery::drawBatteryLevel(TinyScreen display, int x, int y, int height, int width)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h). This function will draw a battery level bar at coordinates (x,y) with a width equal to width and a height equal to height in pixels.


