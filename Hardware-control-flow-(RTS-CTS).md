# Hardware control flow

## FT232RL
The USB-to-serial adapter FT232RL supports hardware control flow (using the RTS/CTS lines), however, it can take up to three characters after the Erika sends its busy signal until the adapter stops sending data. 

> If CTS# is logic 1 it is indicating the external device cannot accept more data. the FTxxx will stop transmitting within 0~3 characters, depending on what is in the buffer.
>
> This potential 3 character overrun does occasionally present problems.

source: https://www.ftdichip.com/Support/FAQs.htm

For our case, this is not enough. 

## Raspberry Pi

(Tested with 3 B+ and Zero) 

The Pi supports RTS/CTS hardware control flow through an alternative mode of the processor.

1. Use a level shifter between the RPi (3V) and the Erika (5V). (Pro tip: Best results can be achieved if you solder the headers on the shifter instead of hoping that they will connect enough by just laying loosely on the breadboard ;)) 
2. Disable Bluetooth on the RPi  3 B+ so that we can use the serial port. To do this, add this line to /boot/config.txt:
dtoverlay=pi3-disable-bt

If you need the serial port and Bluetooth simultaneously, check this 
https://wiki.fhem.de/wiki/Raspberry_Pi_3:_GPIO-Port_Module_und_Bluetooth

3. It is also necessary to disable the system service that initialises the modem so it doesn't use the UART: `sudo systemctl disable hciuart`
4. serial port is /dev/ttyAMA0 
5. use https://github.com/mholling/rpirtscts to set the serial port in the right Mode
6. enable rtscts and set right speed with stty
    `stty -F <device> rtscts`
    `stty -F <device> speed 1200`
    
### Troubleshooting 
If it does not work,
1. double check your tty settings by
     `stty -F <device> -a`
2. Check your solder joints, connections and wiring
3. Use a voltmeter and/or a logic analyzer 

### Q: Can we have the RPi properly configured at boot time?
Currently, we need to run the `rpirtscts` minitool and make the calls to `stty` as mentioned above in order to have the UART (read: serial port) properly configured. Can we get rid of those steps, so that the RPi has the correct configuration while booting already?

We probably need two things in order to achieve this:
1. Set the GPIO Pins 16 and 17 to ALT3 mode, which gives us the RTS/CTS lines (On Pis with a 26-pin header, RTS/CTS are on pins 30 and 31 of the P5 header) `(Todo: check order of RTS/CTS to pins)`
2. Correct stty configuration on startup 

See section below for ideas on how to do that. 

#### ALT3 mode

Current versions of RasPi kernels and firmware like Raspbian use a Device Tree (DT). More info: [Raspberry Pi docs: Device Trees, overlays, and parameters](https://www.raspberrypi.org/documentation/configuration/device-tree.md)

It might be possible to use a device tree overlay to change our pins to the correct mode (similar to how we disabled bluetooth above using `dtoverlay`).

Possible candidate: https://github.com/HiassofT/AtariSIO/tree/master/contrib/rpi
Discussion: https://www.raspberrypi.org/forums/viewtopic.php?t=241623

#### stty

I (cyroxx) thought I had seen something on this aspect, but it turns out that was the kernel command line setting `console=` ([described here]((https://www.raspberrypi.org/documentation/configuration/cmdline-txt.md))) which we do not want.

The only thing I found was to edit the crontab and always set the configuration on reboot:
`@reboot sudo stty -F /dev/ttyAMA0 speed 1200 crtscts`

### General documentation
* [The Raspberry Pi UARTs](https://www.raspberrypi.org/documentation/configuration/uart.md) from the official docs
* [The Kernel Command Line (cmdline.txt)](https://www.raspberrypi.org/documentation/configuration/cmdline-txt.md) from the official docs
* https://elinux.org/RPi_cmdline.txt
* https://elinux.org/RPiconfig

