Welcome to the tinywatch-time plugin API document!

To use the tinywatch-time plugin:
1. Add the `tinywatch-time.zip` to the arduino project.
2. Include the `tinywatch-time.h` header file to the `tinywatch.ino` sketch.
3. Call `TinyWatchTime::setup()` in the `setup()` function to setup the `BLEService`. This allows for communication with the master for time and date information.  
4. To draw the current time call `TinyWatchTime::drawTime(TinyScreen display)` or `TinyWatchTime::drawTime(TinyScreen display, int x, int y, FONT_INFO fontDescriptor)` in the `loop` function of the `tinywatch.ino` sketch. 
5. To draw the current date call `TinyWatchTime::drawDate(TinyScreen display)` or `TinyWatchTime::drawDate(TinyScreen display, int x, int y, FONT_INFO fontDescriptor)` in the `loop` function of the `tinywatch.ino` sketch.

# void TinyWatchTime::setup()
> This function creates the [BLEPeripheral](https://github.com/sandeepmistry/arduino-BLEPeripheral/blob/68f55741060ff3093134742440536cd279e9d2bf/src/BLEPeripheral.h), [BLEService](https://github.com/sandeepmistry/arduino-BLEPeripheral/blob/5c20a1b76f5c60875706ee738a665d16cee3e160/src/BLEService.h), and [BLECharacteristic](https://github.com/sandeepmistry/arduino-BLEPeripheral/blob/5c20a1b76f5c60875706ee738a665d16cee3e160/src/BLECharacteristic.h) that is used to capture time and date information from master (phone).

# void TinyWatchTime::drawTime(TinyScreen display)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw the current time in hh:mm:ss format on the center of the screen.

# void TinyWatchTime::drawTime(TinyScreen display, int x, int y, FONT_INFO fontDescriptor)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw the current time in hh:mm:ss format starting at position `x` and `y` in the font defined by `fontDescriptor`.

# void TinyWatchTime::drawDate(TinyScreen display)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw the current date in MM-DD-YYYY format on the center of the screen.

# void TinyWatchTime::drawTime(TinyScreen display, int x, int y, FONT_INFO fontDescriptor)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw the current date in MM-DD-YYYY format starting at position `x` and `y` in the font defined by `fontDescriptor`.
