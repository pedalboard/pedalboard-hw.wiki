# Building instructions

## Getting the parts

Please find a [shared list on DigiKey](https://www.digikey.ch/de/mylists/list/DJ3I9KG222) with the exact parts the design was tested with
DigiKey might not be the cheapest supplier and not much time was spend search for the cheapest possible parts.

The design is very modular, you can just build the MIDI part of the pedal or just the audio part. In addition, the power supply is also optional.

### Power supply

Since the Power Supply I went a fully isolated DC-DC converter which is (also pretty expensive) but with that I can run the system with a wide range DC (I have a 9V power supply on my board)

My experience with using cheap USB power supplies were not that great, they introduced some noise  to the audio signal path, which I definitely don’t want. With the power supply on my PCB I think I get most of the quality of the HiFi Berry DAC/ADC+.

The system can also be powered from a USB power supply. Be careful not to use both together. When you want to connect the USB port, the Jumper J14 must be removed! Otherwise it might damage either of the power supplies or your computer! Please be careful!



## Tricky sections of the designs

The build is pretty simple, since the design is using only through hole parts (by intention no SMD parts). 

### RGB LEDs

The only tricky parts to solder are the RGB LEDs, because their footprint is pretty dense. Be careful not to apply too much solder to avoid bridges between the pins


### USB Connection
The other ( a bit unconventional ) design is the USB connection between the Pico and the CM4 carrier board:

• On the Pico side I am using spring loaded pins to connect to the test contact pads on the bottom side of the Pico board
• On the CM4 carrier board I am soldering a USB plug to standard pin headers.

### HiFi Berry
I have also desoldered the additional connectors on the HiFi Berry Board to save some space. This however voids the guarantee of the HiFi berry board.

