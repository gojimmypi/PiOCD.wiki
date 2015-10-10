##Compiling OpenOCD on the RaspberryPi:

This is my version of OpenOCD for the RPi using a Bus Pirate, adapted from the 2013 synthetos version:
https://github.com/synthetos/PiOCD (they use the RPi GPIO pins as a jtag device)

This is work in progress, editing the older content to address a variety of errors, updates, etc.

You will need:
* Raspberry Pi
* 6 [Female-to-Female jumper wires](http://www.adafruit.com/products/266)
* Two [Small pin clips](http://www.adafruit.com/products/401) (IC Hooks)

I am using a recent version of [OpenOCD](http://openocd.sourceforge.net/) that has gpio-bitbang capabilities. (May 18, 2015 release v0.9.0 as I write this), and the openocd package that apt-get will give you may be older. This means we have to compile it from the source. Note the synthetos version will likely give errors on the FTDI library stuff due to some code being deprecated.

First, get the dependencies, and then grab the code:<br>
**NOTE: These commands are to be ran on the raspberry pi**
```bash
sudo apt-get update
sudo apt-get install -y autoconf libtool libftdi-dev
git clone --recursive git://git.code.sf.net/p/openocd/code openocd-git
cd openocd-git
```

This is the compile as one massive command, copy and paste it in, and let it run. _**It'll take a while.**_

```bash
{
./bootstrap &&\
./configure --enable-sysfsgpio\
     --enable-maintainer-mode \
     --disable-werror \
     --enable-ep93xx \
     --enable-at91rm9200 \
     --enable-usbprog \
     --enable-presto_libftdi \
     --enable-jlink \
     --enable-vsllink \
     --enable-rlink \
     --enable-arm-jtag-ew \
     --enable-dummy \
     --enable-buspirate \
     --enable-ulink \
     --enable-presto_libftdi \
     --enable-usb_blaster_libftdi \
     --enable-ftdi \
     --prefix=/usr\
&&\
make
} > openocd_build.log 2>&1
```

*Note:* You might get an error about not having makeinfo. It's not a problem.

Now, to actually install OpenOCD (You'll probably be asked for your password for any command that starts with `sudo`):

```bash
sudo make install
sudo cp -r tcl/ /usr/share/openocd
cd /usr/share/openocd/board
sudo wget https://gist.github.com/giseburt/e832ed40e3c77fcf7533/raw/e8c71233970e4d42eed7c3bf4b13390cdcf2a1fd/raspberrypi-due.tcl
```

##Wiring it up:

_TODO: Add images, cleanup description._

Connect these pins from the BusPirate to the Linksys (ideally with the power off -- you've been warned):

| Linksys | Pin |  color   |  BP JTAG |   | Linksys | Pin | color | BP JTAG |
|:--------|-----|----------|----------|---|---------|-----|-------|--------:|
|  vref?  |  1  |  (none)  |          | - |   GND   |  2  | black |   GND   |
|  nTRST  |  3  |  (none)  |  MOSI    | - |   GND   |  4  | (none)|         |
|   TDI   |  5  |  orange  |  MISO    | - |   GND   |  6  | (none)|         |
|   TMS   |  7  |   red    |  CS      | - |   GND   |  8  | (none)|         |
|   TCK   |  9  |   yellow |  CLK     | - |   GND   | 10  | (none)|         |
|   TDO   | 11  |  brown   |          | - |   GND   | 12  | (none)|         |
| vref?   | 14  |  (none)  |          | - |   GND   | 14  | (none)|         |

The JTAG header on the link is the 7x2 pin header pad ad the edge of the board. I used a solder-sucker to remove the solder to insert a header. I didn't have a 7-position, so I simply pulled out the pin in position number 8.

OpenWRT has some jtag pinouts:
http://wiki.openwrt.org/doc/hardware/port.jtag#headers
However I wasted hours assuming the Linksys had the same pin layout as the 14 pin listed there (
3  TDI   to MOSI;
5  TDO   to MISO;
7  TMS   to CS;
9  TCK   to CLK) - which is NOT the pin configuration on the Linksys! So after exhausting all options, keeping in mind I had never actually done any of this stuff before... I re-googled jtag 14 pin and found this link: http://www.jtagtest.com/pinouts/arm14 which had a different layout than the openwrt one. (although jtag is supposedly a "standard", it seems in reality to be more of a "suggestion")



##Running it:

Test that it connects properly:

```bash
sudo openocd -s /usr/share/openocd -f board/raspberrypi-due.tcl
```

You should get something that looks like this:
```text
pi@raspberrypi:~$ sudo openocd -s /usr/share/openocd -f board/raspberrypi-due.tcl
Open On-Chip Debugger 0.7.0-dev-00217-g74db7f9 (2013-04-03-02:00)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.sourceforge.net/doc/doxygen/bugs.html
Info : only one transport option; autoselect 'jtag'
SysfsGPIO nums: tck = 11, tms = 25, tdi = 10, tdi = 9
SysfsGPIO num: trst = 7
adapter speed: 500 kHz
adapter_nsrst_delay: 100
jtag_ntrst_delay: 100
cortex_m3 reset_config sysresetreq
Info : SysfsGPIO JTAG bitbang driver
Info : This adapter doesn't support configurable speed
1Info : JTAG tap: sam3.cpu tap/device found: 0x4ba00477 (mfg: 0x23b, part: 0xba00, ver: 0x4)
Info : sam3.cpu: hardware has 6 breakpoints, 4 watchpoints
```

Now, on you dekstop computer you can run gdb, but it *has to be the arm gdb*. I'm using [Yatargo](http://www.yagarto.de/) on OS X. You can also dig around in the Arduino distribution and find it.

## Debugging an Arduino sketch

Make sure you can program the Due from the Arduino environment normally.

From this link:
http://arduino.stackexchange.com/questions/3822/does-atmega-328-2560-chips-support-jtag-type-programmer-and-hardware-debugger

It appears you cannot use an ATMEGA328: "The ATmegaXX8 does not support JTAG, but the ATmegaXX0, 'XX1, and 'XX4 do"

Turn on "Show verbose output during: [X] Debugging" in the Arduino preferences, and then compile your sketch.

You should see a line similar (on OS X) to this one, near the end of the listing in the Arduino console (lines broken for readability):

```bash
/Applications/Arduino.app/Contents/Resources/Java/hardware/tools/g++_arm_none_eabi/bin/arm-none-eabi-objcopy -O binary
/var/folders/bw/rccswxcn1vx0c_9_dwcrcp700000gn/T/build3809724137291763729.tmp/DebugTest.cpp.elf
/var/folders/bw/rccswxcn1vx0c_9_dwcrcp700000gn/T/build3809724137291763729.tmp/DebugTest.cpp.bin
```

Copy the part that starts with `/` and ends with `arm-none-eabi-objcopy` and replace the `objcopy` with `gdb` to make the gdb command. (Add `.exe`  and flip the slashes as needed for windows.) Paste that into a command line, and add a space.

Now, copy the part that starts with `/` and ends with `.elf` and paste it at the end of the gdb command.

You should get something like this (except you won't have `[...]` -- I put those there because the command get really long):

```text
/Applications/Arduino.app/[...]/bin/arm-none-eabi-gdb /var/[...]/DebugTest.cpp.elf
GNU gdb (GDB) 7.0.50.20100218-cvs
Copyright (C) 2010 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "--host=i386-apple-darwin10.3.0 --target=arm-none-eabi".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /private/var/[...]/DebugTest.cpp.elf...done.
(gdb) 
```
I was never able to actually get this to work. I found this comment:

If you want to debug ATMegas, you must stick to the Atmel tools - i.e. JTAGICE or AVR Dragon for a low cost options. 

Mega328 doesn't have JTAG at all (only Atmel-specific DebugWire). The Megas which do have JTAG (e.g. ATMega32) use a proprietary variant of the commands that is not documented, so a generic JTAG adapter won't work. If you want to use AVRs, you are pretty much stuck with Atmel tools.

Here: http://www.eevblog.com/forum/microcontrollers/atmega328p-jtag-programmer-recommendation/

Now, you need the IP or DNS address of the Pi. On my local network, it's address is `raspberrypi` -- replace that as you see it below as needed.

( SIDE NOTE:
Making ssh keys are beyond the scope of this, but here's the command I used to send the keys to the Pi (whose) so that I won't have to enter my password anymore:
`cat ~/.ssh/id_rsa.pub | ssh pi@raspberrypi -C "mkdir .ssh; cat - >> ~/.ssh/authorized_keys"`
)

Now, at the `(gdb)` prompt, enter `target extended-remote raspberrypi:3333`, and it should look like this:

```
(gdb) target extended-remote raspberrypi:3333
Remote debugging using raspberrypi:3333
0x00080170 in Reset_Handler ()
(gdb) 
```

Now you have debugger control of the Due, from your computer, through the Pi.

## A few commands

`quit` -- exits the debugger. (You'll still need to hit Ctrol-C on the Pi to stop the OpenOCD that's running)
`monitor reset halt` -- restarts the Due and stops it before running
`run` -- almost the same, starts he Due from reset-state (I believe this may not wipe RAM or registers properly)
`load` -- upload the hex file. (Will also cause gdb to rescan it for changes.) _You can recompile in the Arduino, and upload right over the debug connection._
`file <filename.elf>` -- loads another `.elf` file into gdb. Use `load` to upload it.
`^c` -- type Control-C to stop the sketch running and drop into the debugger.
`break <function|filename:line>` -- see the gdb command reference. Note: gdb doesn't know about the .ino file, and so it's difficult to see code that's in the sketch. This is a problem I'm yet to overcome properly.
`c` -- short for continue. Resumes running after a break.
`s` -- single-line step, over subroutines.
`n` -- next line -- single line step _into_ subroutines.

See the [gdb quick reference](http://refcards.com/docs/peschr/gdb/gdb-refcard-a4.pdf) for more commands. Google is your friend as well.

I was even able to run it with the Pi connected to the network via WiFi.
