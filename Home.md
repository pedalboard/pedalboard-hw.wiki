# Build instructions V2.X

Version 2 is easy to build with simple tools, because there are no SMD parts. 

## Getting the parts

Please find a [shared list on DigiKey](https://www.digikey.ch/de/mylists/list/DJ3I9KG222/revision/89T9LHHN6M) with the exact parts the design was tested with
DigiKey might not be the cheapest supplier and not much time was spend search for the cheapest possible parts.

The design is very modular, you can just build the MIDI part of the pedal or just the audio part. In addition, the power supply is also optional. The parts on the shared DigiKey list are tagged with the module (MIDI,AUDIO,PSU) to filter the list.

### Power supply

Since the Power Supply uses a fully isolated DC-DC converter (which is pretty expensive).  The [DC-DC converter](https://pedalboard.github.io/pedalboard-hw-site/Datasheets/PDQE15-Q24-S5-D.pdf) supports a wide range of input voltages between 9 and 36V.

Using cheap USB power supplies can be problematic, they might introduce some noise to the audio signal path, which we want to avoid. With the power supply on the PCB you can get most of the audio quality of the HiFi Berry DAC/ADC+.

IMPORTANT: The system can also be powered from a USB power supply. Be careful not to use both together. When you want to connect the USB port, the Jumper J14 must be removed! Otherwise it might damage either of the power supplies or your computer! Please be careful!

### Audio Module

In addition to the parts mentioned on the shared DigiKey list you will need:
- Raspberry Pi [Compute Module 4](https://www.raspberrypi.com/products/compute-module-4/)
- Waveshare [CM4 Nano A](https://www.waveshare.com/wiki/CM4-NANO-A)
- HiFiBerry [DAC+ ADC PRO](https://www.hifiberry.com/shop/boards/hifiberry-dac-adc-pro/)

### Midi Module

You have to decide for a variant for MIDI connectivity:

* On-board [DIN-5](https://pedalboard.github.io/pedalboard-hw-site/Datasheets/MIDI_OUT.pdf) connectors J1, J2
* On-board [3.5mm jack](https://pedalboard.github.io/pedalboard-hw-site/Datasheets/MIDI%20OUT%20J.pdf) connectors J16, J17
* Off-board midi plugs of your choice wired to J15


## Tricky sections of the designs

The build is pretty simple, since the design is using only through hole parts (by intention no SMD parts). 

### RGB LEDs

The only tricky parts to solder are the RGB LEDs, because their footprint is pretty dense. Be careful not to apply too much solder to avoid bridges between the pins


### USB Connection
The other (a bit unconventional) design is the USB connection between the Pico and the CM4 carrier board:

- On the Pico side [spring loaded pins](https://pedalboard.github.io/pedalboard-hw-site/Datasheets/Pico%20USB%20TP.pdf) are connecting to the test contact pads on the bottom side of the Pico board
   ![pico-usb](https://github.com/pedalboard/pedalboard-hw/blob/main/img/pico-usb.png)
- On the CM4 carrier board soldering a [USB plug](https://pedalboard.github.io/pedalboard-hw-site/Datasheets/USB_A.pdf) to standard pin headers.
   ![cm4-usb](https://github.com/pedalboard/pedalboard-hw/blob/main/img/cm4-usb.png)

### HiFi Berry
I have also desoldered the additional connectors on the HiFi Berry Board to save some space. This however voids the guarantee of the HiFi berry board.

