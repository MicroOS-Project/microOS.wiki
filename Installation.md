## Installation

To start with, you will need to have pip and git command line tools installed on your computer.

Now we need to install some other programs with pip:

```
pip3 install esptool
pip3 install thonny
```

Then download the microOS and firmware repository:

```
git clone https://github.com/asherevan/microOS.git
git clone https://github.com/russhughes/st7789_mpy
```

Now we need to flash the firmware to the device.<br>
Plug in your esp32 with a usb cable, then issue these commands on your computer:

```
cd st7789_mpy/firmware/GENERIC_7789
esptool erase_flash
esptool write_flash 0x1000 firmware.bin
```

When all of that has finished, run `thonny`.
When it has loaded, press "Configure Interpreter".