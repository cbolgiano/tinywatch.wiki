Welcome to the tinywatch-vibrate plugin API document!

To use the tinywatch-vibrate plugin:
1. Add the `tinywatch-vibrate.zip` to the arduino project.
2. Include the `tinywatch-vibrate.h` header file to the `tinywatch.ino` sketch.
3. Call `TinyWatchVibrate::vibrate()` or `TinyWatchBattery::vibrateOff()` in the `loop` function of the `tinywatch.ino` sketch.

### void TinyWatchVibrate::vibrate()
> Sets array of digital pins called piezoPins to high. This turns on vibration.

### void TinyWatchVibrate::vibrateOff()
> Sets array of digital pins called piezoPins to low. This turns off vibration.