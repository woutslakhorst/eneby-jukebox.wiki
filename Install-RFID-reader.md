# UART rfid reader

TODO: scanned HEX is 3A0019FFA874.. ignore 3A, then read 7 bytes!

## Connecting pins

I used a Grove 125 khz rfid reader. The VCC of the device is connected to pin 2 (5V) and the GND is connected to pin 9 (GND). RCV is connected to pin 10(BCM15) and TX to pin 8(BCM14) (uart). 

Background info on https://www.raspberrypi.org/documentation/configuration/uart.md

### Logical converter

A logical voltage converter has to be used to go from 5V to 3.3V. I used this one: https://www.tinytronics.nl/shop/nl/spanning-converters/level-converters/i2c-uart-bi-directionele-logic-level-converter-5v-3.3v-2-kanaals-met-voeding. 

Connected as:

* AVCC connected to 5V on PI
* ASCL connected to TX on rfid board 
* ASDA connected to RX on rfid board 
* AGND connected to GND on PI

* BVCC not connected
* BSCL connected to RX pin on PI
* BSDA connected to TX pin on PI
* BGND connected to GND on PI


## Configure Pi

UART first has to be enabled via by adding `dtoverlay=uart2` to `/boot/config.txt`.

## Testing

https://unix.stackexchange.com/questions/42376/reading-from-serial-from-linux-command-line

Using:
```
cat < /dev/ttyS0
```

# Prototype (old)

The prototype version used a usb reader that identified itself as HID device. Code can be found in the prototype branch.

The cheap RFID reader I got from China doesn't need any installation. It identifies itself as keyboard (HID device). In order to use it, you must find the vendor ID and device ID. When plugged into my Mac I could find it with the `lsusb` utility. For the raspberry I used the script from https://github.com/balag3/RFID_reader. (added as rfid.py in the repo)

In my case the vendor ID is: `ffff` and product ID is: `0035`

**If your vendor and product is different, the code must be altered** (sorry, this could be a configuration of course)

## Test device

To test the reader, just ssh into the Pi (or use screen and keyboard) and scan a RFID card, it'll output the card number on the screen followed by a newline.

## Make HID device accessible

For the software to access a HID device, it must be added to `/etc/udev/rules.d`. Basically you'll be eavesdropping to keyboard input... There's an example file in this repo called `50-usb-rfid-reader.rules`.

## Mac curiosity

In the code you'll find that I write 3 bytes back to the device. For some reason when the reader was connected to my Mac it only read the right code the first time after that only garbage comes out. I figured out something somewhere was off (like a single bit or so) so I tried to write stuff back to reset things. Turned out that worked.