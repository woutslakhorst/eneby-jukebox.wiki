The cheap RFID reader I got from China doesn't need any installation. It identifies itself as keyboard (HID device). In order to use it, you must find the vendor ID and device ID. When plugged into my Mac I could find it with the `lsusb` utility. For the raspberry I used the script from https://github.com/balag3/RFID_reader.

In my case the vendor ID is: `ffff` and product ID is: `0035`

**If your vendor and product is different, the code must be altered** (sorry, this could be a configuration of course)

## Test

To test the reader, just ssh into the Pi (or use screen and keyboard) and scan a RFID card, it'll output the card number on the screen followed by a newline.

## Mac curiosity

In the code you'll find that I write 3 bytes back to the device. For some reason when the reader was connected to my Mac it only read the right code the first time after that only garbage comes out. I figured out something somewhere was off (like a single bit or so) so I tried to write stuff back to reset things. Turned out that worked.