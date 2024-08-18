### Parts you'll need

These are the parts I used. If you use others, they may or may not work with the code.

* [Analog Joystick](http://www.amazon.com/HiLetgo-Controller-JoyStick-Breakout-Arduino/dp/B00P7QBGD2)
* [Lolin32 (or other esp32 board)](http://www.amazon.com/dp/B077KJNVFP)
* [OLED DISPLAY (See note below)](http://www.amazon.com/MakerFocus-Display-1-3inch-Interface-Routines/dp/B07P9X3L7M)
* [Jumper Cables (You only need these if you don't already have enough)](http://www.amazon.com/dp/B01EV70C78)
* [SD card reader](https://www.amazon.com/dp/B0B779R5TZ)

>[!IMPORTANT]
>The screen is a very cheap Chinese screen, and may or may not work.
>Other screens should work though, they just need to be the ST7789 driver, use the four line SPI interface, and (for now) be 240x240 resolution.

### Assembly

Now that you have all the parts, let's put it all together!

Here are all the pins and what they go to:

**Screen:**

GND - GND<br>
VCC - 22<br>
SCL - 14<br>
SDA - 13<br>
RES - 27<br>
DC  - 26<br>

**SD Reader:**

GND - GND<br>
VCC - 3V3<br>
MISO- 19<br>
MOSI- 23<br>
SCK - 18<br>
CS  - 5<br>

**Joystick:**

SW  - 32<br>
VRy - 39<br>
VRx - 36<br>
5V+ - 3V3<br>
GND - GND<br>

As I do not have fritzing, if you want a diagram, I have done my best and [hand drawn one](https://github.com/asherevan/microOS/blob/main/Circut.pdf). But if you would like to create one, please do!