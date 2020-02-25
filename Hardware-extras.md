We're using a Pi, no Pi without some hardware integration.

## Status led

I used pin 8 (TXD) to indicate the status (Pin 9 for ground). See for pin layout: https://pinout.xyz/.
For different leds you'll need different resistors. I used this site to calculate it: https://www.ledtuning.nl/nl/resistor-calculator. Note that the Pi outputs 3.3V. My green led required 180 Ω.

By default the Pi doesn't output anything on pin 8. It has to be enabled in `/boot/config.txt`:

```
enable_uart=1
```

## On/off switch

## Start/Stop sound