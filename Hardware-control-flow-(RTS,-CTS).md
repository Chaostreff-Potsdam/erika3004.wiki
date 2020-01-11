Hardware control flow allows us to use the Erika with maximum speed. Without that, we would need to wait long enough until we can be sure that the Erika is ready to receive the next character.

## Raspberry Pi

(Tested with 3 B+ and Zero) 

The Pi supports RTS/CTS hardware control flow through an alternative mode of the processor.

1. Use a level shifter between the RPi (3V) and the Erika (5V). (Pro tip: Best results can be achieved if you solder the headers on the shifter instead of hoping that they will connect enough by just laying loosely on the breadboard ;)) 
2. Disable Bluetooth on the RPi  3 B+ so that we can use the serial port. To do this, add this line to `/boot/config.txt`:
```dtoverlay=pi3-disable-bt```

If you need the serial port and Bluetooth simultaneously, check this 
https://wiki.fhem.de/wiki/Raspberry_Pi_3:_GPIO-Port_Module_und_Bluetooth

3. It is also necessary to disable the system service that initialises the modem so it doesn't use the UART: `sudo systemctl disable hciuart`
4. serial port is `/dev/ttyAMA0`
5. Retrieve the device trees from https://github.com/HiassofT/AtariSIO/tree/master/contrib/rpi
6. Put the `uart-ctsrts.dtbo` in the `/boot/overlays` directory. The file should belong to `root` and have the file permissions `-rwxr-xr-x`. 
7. Add `dtoverlay=uart-ctsrts` to your `/boot/config.txt`
8. Disable serial login shell with raspi-config, leave serial hardware enabled!!
9. Reboot.
10. Check the settings with `stty -F <device> -a`. Speed should be set to 1200 baud and crtscts should be enabled (see screenshot below).

![stty example with correct baud rate and enabled RTS/CTS](https://raw.githubusercontent.com/wiki/Chaostreff-Potsdam/erika3004/stty.png)


#### ALT3 mode

The above approach uses the Device Tree to set the Raspi GPIO Pins 16 and 17 to ALT3 mode, which gives us the RTS/CTS lines.

In case you have a Raspi with a 26-pin header, RTS/CTS are on pins 30 and 31 of the P5 header. For this, you will need `uart-ctsrts-p5` instead of `uart-ctsrts` in the above step-by-step guide.

Current versions of RasPi kernels and firmware like Raspbian use a Device Tree (DT) in order to .
More info: [Raspberry Pi docs: Device Trees, overlays, and parameters](https://www.raspberrypi.org/documentation/configuration/device-tree.md)

Discussion: [RaspberryPi Forum: How to enable CTS RTS for Raspberry Pi 3 b+ UART](https://www.raspberrypi.org/forums/viewtopic.php?t=241623)

### Alternative to the Device Tree approach

5. use https://github.com/mholling/rpirtscts to set the serial port in the right Mode
6. enable rtscts and set right speed with stty<br>
   `stty -F <device> rtscts`<br>
   `stty -F <device> speed 1200`

These steps have to be repeated after every reboot.


## FT232RL
The USB-to-serial adapter FT232RL supports hardware control flow (using the RTS/CTS lines), however, it can take up to three characters after the Erika sends its busy signal until the adapter stops sending data. 

> If CTS# is logic 1 it is indicating the external device cannot accept more data. the FTxxx will stop transmitting within 0~3 characters, depending on what is in the buffer.
>
> This potential 3 character overrun does occasionally present problems.

source: https://www.ftdichip.com/Support/FAQs.htm

For our case, this is not enough. 
 
## Troubleshooting 
If it does not work,
1. double check your tty settings by
     `stty -F <device> -a`
2. Check your solder joints, connections and wiring
3. Use a voltmeter and/or a logic analyzer 

### General documentation
* [The Raspberry Pi UARTs](https://www.raspberrypi.org/documentation/configuration/uart.md) from the official docs
* [The Kernel Command Line (cmdline.txt)](https://www.raspberrypi.org/documentation/configuration/cmdline-txt.md) from the official docs
* https://elinux.org/RPi_cmdline.txt
* https://elinux.org/RPiconfig

