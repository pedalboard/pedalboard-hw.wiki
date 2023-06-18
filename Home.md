# Building instructions

## Getting the parts

Please find a [shared list on DigiKey](https://www.digikey.ch/de/mylists/list/DJ3I9KG222) with the exact parts the design was tested with
DigiKey might not be the cheapest supplier and not much time was spend search for the cheapest possible parts.

Especially for the Power Supply I went a fully isolated DC-DC converter which is (also pretty expensive) but with that I can run the system with a wide range DC (I have a 9V power supply on my board)

My experience with using cheap USB power supplies were not that great, they introduced some noise  to the audio signal path, which I definitely don’t want. With the power supply on my PCB I think I get most of the quality of the HiFi Berry DAC/ADC+.

Of course you can run the system also from a USB power supply and not use the on-board power supply at all. Just be careful not to use both together. When you want to connect the USB port, the Jumper J14 must be removed! Otherwise it might damage either of the power supplies or your computer! Please be careful!

By intention I did not want to have an additional pre-amp in front of the HiFi Berry. The reason is mostly that I have a very high quality pre-amp already on my pedalboard. I did not want to plug the guitar directly into the HiFi Berry. (To be honest I never tried).  Building a high quality audio pre-amp is also not that easy.


## Tricky designs

The build is pretty simple, since the design is using only through hole parts (by intention no SMD parts).  The only tricky parts to solder are the RGB LEDs, because their footprint is pretty dense.

The other ( a bit unconventional ) design is the USB connection between the Pico and the CM4 carrier board:

• On the Pico side I am using spring loaded pins to connect to the test contact pads on the bottom side of the Pico board
• On the CM4 carrier board I am soldering a USB plug to standard pin headers.

I have also desoldered the additional connectors on the HiFi Berry Board to save some space. This however voids the guarantee of the HiFi berry board.

