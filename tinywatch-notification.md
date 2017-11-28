Welcome to the tinywatch-notification plugin API document!

To use the tinywatch-notification plugin:
1. Add the `tinywatch-notification.zip` to the arduino project.
2. Include the `tinywatch-notification.h` header file to the `tinywatch.ino` sketch.
3. Call `TinyWatchNotification::setup()` in the `setup` function of the `tinywatch.ino` sketch.
4. To draw text to show that a notification fired call `TinyWatchNotification::drawNotification(TinyScreen display)` or `TinyWatchNotification::drawNotification(TinyScreen display, int x, int y, FONT_INFO fontDescriptor, char* customMsg)` in the `loop` function of the `tinywatch.ino` sketch.

### int isNotification
> This variable can be used to determine if a notification have been fired from master (phone).

### void TinyWatchDisplay::setup()
> This function creates the [BLECharacteristic](https://github.com/sandeepmistry/arduino-BLEPeripheral/blob/5c20a1b76f5c60875706ee738a665d16cee3e160/src/BLECharacteristic.h) to determine if a notification was fired from master (phone).

### void TinyWatchDisplay::drawNotification(TinyScreen display)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw 'Alert!' to the center of the screen when a notification fires.

### void TinyWatchDisplay::drawNotification(TinyScreen display, int x, int y, FONT_INFO fontDescriptor, char* customMsg)
> The `display` parameter is used to reference [TinyScreen](https://github.com/TinyCircuits/TinyCircuits-TinyScreen_Lib/blob/518460697381dd8d1c6908e4b0ea04589f934771/TinyScreen.h).  This function will draw `customMsg` starting at position `x` and `y` in the font defined by `fontDescriptor` when a notifications fires.