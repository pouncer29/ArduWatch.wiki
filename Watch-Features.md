# Watch Features
-----------------
The Ardu Watch utilizes an Adafruit [Ultimate GPS](https://learn.adafruit.com/adafruit-ultimate-gps/overveiw) to Collect and provide metrics to the watch via an Adafruit 12 LED [NeoPixel](https://learn.adafruit.com/adafruit-neopixel-uberguide/the-magic-of-neopixels) Ring. These Features are divided into the following Feature classes:

## Clock
- Parses time info from the gps and displays it in an analog format

## Speedometer
- GPS Signal depending, will provide speedometer data to the watch. Starting at the bottom, lights increase at intervals of 30 kmph. Because metric is a real system of measurement.

## Compass 
- GPS Signal depending will provide heading inormation to the watch. With the top of the watch as North, each LED represents 30<sup>o</sup> to either directions.

## Flashlight/Party Mode
- A flashlight and a Party. Does No GPS required. 

## Debug Mode
- todo
