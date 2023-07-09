[picoprobe](https://github.com/raspberrypi/picoprobe) can be used for both
Raspberry Pi and Pico.

There is a special [hardware](https://www.raspberrypi.com/products/debug-probe/) available from Raspberry.
But if you have a spare Pico board laying around it can also be used. You only need to install the latest
[picoprobe.uf2](https://github.com/raspberrypi/picoprobe/releases) and you are ready to go.

## Raspberry Pi Serial communication

See the below picture for how to wire the pico-probe to the Raspberry Pi on pedalboard-hw

![wiring picoprobe with rpi](https://github.com/pedalboard/pedalboard-hw/blob/main/img/debug-audio.png)


After connecting the USB to the picoprobe you can to the ELK Audio OS with the following command (Mac OSX)

```
screen /dev/cu.usbmodem2102 57600
```

## Raspberry Pico with probe-run