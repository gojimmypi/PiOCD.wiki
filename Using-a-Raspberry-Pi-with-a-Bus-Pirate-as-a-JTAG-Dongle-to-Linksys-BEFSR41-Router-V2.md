This is my version of OpenOCD for the RPi using a Bus Pirate, adapted from the 2013 synthetos version:
https://github.com/synthetos/PiOCD (they use the RPi GPIO pins as a jtag device, not the bus pirate - that's why I did not update their wiki)

This is work in progress, as I learn more I am adding more content.

You will need:
* Raspberry Pi
* Bus Pirate (with appropriate firmware that supports jtag; not all do!)
* 6 [Female-to-Female jumper wires](http://www.adafruit.com/products/266)

## Testing the Bus Pirate
If you'd like to test the Bus Pirate, install a terminal program such as minicom:

```bash
sudo apt-get install minicom
dmesg | grep tty
```
The Bus Pirate is 115200, 8N1, no hardware flow control, no software flow control. Make sure that OpenOCD is not connected to the bus pirate if you want to connect with minicom. I set the defaults like this:

```bash
sudo minicom -s
```
and changed the Serial Port Setup to look like this (your /dev/USB[n] may vary)
```
    +-----------------------------------------------------------------------+
    | A -    Serial Device      : /dev/ttyUSB0                              |
    | B - Lockfile Location     : /var/lock                                 |
    | C -   Callin Program      :                                           |
    | D -  Callout Program      :                                           |
    | E -    Bps/Par/Bits       : 115200 8N1                                |
    | F - Hardware Flow Control : No                                        |
    | G - Software Flow Control : No                                        |
    |                                                                       |
    |    Change which setting?                                              |
    +-----------------------------------------------------------------------+
``` 
Once configured, one may "Save setup as default", which will save this as the default configuration for future connections (see /etc/minicom/minirc.dfl). I don't think the daemon stops running just because the SSH window is closed, so if you've already launched OpenOCD, you'll need to kill the process (or reboot). However I was not able to connect to port 4444 after closing the SSH session, but I also could not use minicom to connect to the Bus Pirate, so I reboot (unplug and reconnect the Bus Pirate). You should see a "HiZ>" prompt. Type a question mark to see the Bus Pirate commands available:

```text
HiZ>?
 General                                        Protocol interaction
 ---------------------------------------------------------------------------
 ?      This help                       (0)     List current macros
 =X/|X  Converts X/reverse X            (x)     Macro x
 ~      Selftest                        [       Start
 #      Reset the BP                    ]       Stop
 $      Jump to bootloader              {       Start with read
 &/%    Delay 1 us/ms                   }       Stop
 a/A/@  AUXPIN (low/HI/READ)            "abc"   Send string
 b      Set baudrate                    123
 c/C    AUX assignment (aux/CS)         0x123
 d/D    Measure ADC (once/CONT.)        0b110   Send value
 f      Measure frequency               r       Read
 g/S    Generate PWM/Servo              /       CLK hi
 h      Commandhistory                  \       CLK lo
 i      Versioninfo/statusinfo          ^       CLK tick
 l/L    Bitorder (msb/LSB)              -       DAT hi
 m      Change mode                     _       DAT lo
 o      Set output type                 .       DAT read
 p/P    Pullup resistors (off/ON)       !       Bit read
 s      Script engine                   :       Repeat e.g. r:10
 v      Show volts/states               ;       Bits to read/write e.g. 0x55;2
 w/W    PSU (off/ON)            <x>/<x= >/<0>   Usermacro x/assign x/list all
``` 
Type i to see Version/Status info. Note that I upgraded to v6.1, as the as-shipped version did not support jtag.

```text
Bus Pirate v3.a
Firmware v6.1 r1676  Bootloader v4.4
``` 
You can also type a tilde (and enter) to show diagnostics. Note the instructions to disconnect jtag device, and wire some pins together. The self test works without the wires, but of course also expect a few errors.

##Compiling OpenOCD on the RaspberryPi:

I am using a recent version of [OpenOCD](http://openocd.sourceforge.net/) specifically the May 18, 2015 release v0.9.0 as I write this. The openocd package that apt-get will give you may be older. This means we have to compile it from the source. Note the synthetos version will likely give errors on the FTDI library stuff due to some code being deprecated. Specifically I removed their ftdi parameters and added the `--enable-ftdi`

First, get the dependencies, and then grab the code:<br>
**NOTE: These commands are meant to be run on the raspberry pi shell prompt**
```bash
sudo apt-get update
sudo apt-get install -y autoconf libtool libftdi-dev
sudo apt-get install libusb.1
git clone --recursive git://git.code.sf.net/p/openocd/code openocd-git
cd openocd-git
```

This is the compile as one massive command, copy and paste it in, and let it run. _**It'll take a while.**_ Results are saved to the openocd_build.log file.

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

Now, to actually install OpenOCD (You may be asked for your password for any command that starts with `sudo`):

```bash
sudo make install
sudo cp -r tcl/ /usr/share/openocd
cd /usr/share/openocd/board
sudo nano /usr/share/openocd/board/buspirate.cfg
```

nano should open to a blank file. Enter this text for the buspirate.cfg file:
```bash
source [find interface/buspirate.cfg]
interface buspirate
buspirate_port /dev/ttyUSB0
buspirate_vreg 0
buspirate_mode open-drain
buspirate_pullup 1
buspirate_speed normal
```
I read some contradictory things online regarding the support for comments in this file. So I omitted them all.

##Wiring it up:

_TODO: Add images, cleanup description._

Connect these pins from the BusPirate to the Linksys BEFSR41 V2 (ideally with the power off -- you've been warned):

| Linksys | Pin |  color   |  BP JTAG |   | Linksys | Pin | color | BP JTAG |
|:--------|-----|----------|----------|---|---------|-----|-------|--------:|
|  vref?  |  1  |          |          | - |   GND   |  2  | black | **GND** |
|  nTRST  |  3  |          |          | - |   GND   |  4  |       |         |
| **TDI** |  5  |  orange  |  MOSI    | - |   GND   |  6  |       |         |
| **TMS** |  7  |   red    |  CS      | - |   GND   |  8  |       |         |
| **TCK** |  9  |  yellow  |  CLK     | - |   GND   | 10  |       |         |
| **TDO** | 11  |  brown   |  MISO    | - |   n/c?  | 12  |       |         |
| vref?   | 13  |          |          | - |   GND   | 14  |       |         |

The JTAG header on the link is the 7x2 pin header pad at the edge of the board. I used a solder-sucker to remove the solder to insert a header. I didn't have a 7-position, so I simply pulled out the pin in position number 8. Other versions of this router may have different pin configurations.

Until I upload some pictures, you can see a tear-down of the Linksys BEFSR41 here from the great folks at ifixit: https://www.ifixit.com/Teardown/Linksys+BEFSR41+Teardown/2957 (although they have a slightly different board version). I found a much better picture that matches my unit here: http://www.ljmsite.com/tech/Linksys_BEFSR41/

The ljmsite link also indicates this hardware onboard (which does indeed appear to match my hardware):

CPU
Samsung S3C4510001 
ARM7TDI CPU at 50 MHz. The link above is for the S3C4510B, not the S3C4510001 that this router uses.  

Flash memory
MX 29F040QC-90 
5 Volt CMOS equal sector Flash Memory (512Kbit x 8) 
Total : 0.5 Mbyte (4Mbits)  

SDRAM memory
SI IC41C16256-35K x2 
512Kbyte - 256K x 16 (4 Mbits) dynamic RAM with EDO race mode  

Ethernet controllers
RealTek RTL8019AS ISA Full-Duplex Ethernet Controller
KENDIN KS8995E 5-Port 10/100 Integrated Switch
 

OpenWRT has some jtag pinouts:
http://wiki.openwrt.org/doc/hardware/port.jtag#headers
However I wasted hours assuming the Linksys had the same pin layout as the 14 pin listed there (
3  TDI   to MOSI;
5  TDO   to MISO;
7  TMS   to CS;
9  TCK   to CLK) - which is NOT the pin configuration on the Linksys! So after exhausting all options, keeping in mind I had never actually done any of this stuff before... I re-googled jtag 14 pin and found this link: http://www.jtagtest.com/pinouts/arm14 which had a different layout than the openwrt one. (although jtag is supposedly a "standard", it seems in reality to be more of a "suggestion")



##Running OpenOCD with the Bus Pirate:

Test that it connects properly:

```bash
sudo openocd -s /usr/share/openocd -f board/buspirate.cfg
```
Note that OpenOCD runs as a daemon, so there's not much else to do with this terminal session other than see output. 

You should get something that looks like this:
```text
pi@raspberrypi ~ $ sudo openocd -s /usr/share/openocd -f board/buspirate.cfg
Open On-Chip Debugger 0.10.0-dev-00040-gd52070c (2015-10-09-16:51)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Warn : Adapter driver 'buspirate' did not declare which transports it allows; assuming legacy JTAG-only
Info : only one transport option; autoselect 'jtag'
srst_only separate srst_gates_jtag srst_open_drain connect_deassert_srst
Warn : Interface already configured, ignoring
Info : Buspirate Interface ready!
Info : This adapter doesn't support configurable speed
Warn : There are no enabled taps.  AUTO PROBING MIGHT NOT WORK!!
Info : JTAG tap: auto0.tap tap/device found: 0x1f0f0f0f (mfg: 0x787, part: 0xf0f0, ver: 0x1)
Warn : AUTO auto0.tap - use "jtag newtap auto0 tap -irlen 4 -expected-id 0x1f0f0f0f"
Warn : gdb services need one or more targets defined
```
The most important line is the one with "Info : JTAG tap: auto0.tap tap/device found". When I was using the WRONG pins, this is the response I received:

```text
pi@raspberrypi ~ $ sudo openocd -s /usr/share/openocd -f board/buspirate.cfg
Open On-Chip Debugger 0.10.0-dev-00040-gd52070c (2015-10-09-16:51)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Warn : Adapter driver 'buspirate' did not declare which transports it allows; assuming legacy JTAG-only
Info : only one transport option; autoselect 'jtag'
srst_only separate srst_gates_jtag srst_open_drain connect_deassert_srst
Warn : Interface already configured, ignoring
Info : Buspirate Interface ready!
Info : This adapter doesn't support configurable speed
Warn : There are no enabled taps.  AUTO PROBING MIGHT NOT WORK!!
Error: JTAG scan chain interrogation failed: all ones
Error: Check JTAG interface, timings, target power, etc.
Error: Trying to use configured scan chain anyway...
Warn : Bypassing JTAG setup events due to errors
Warn : gdb services need one or more targets defined
```
The big indicator that things are not working at all: "Error: JTAG scan chain interrogation failed: all ones"


##Connect another SSH session to the RPi
Open a new SSH session if you actually want to interact with the OpenOCD JTAG session. (the putty right-click on header bar to open a duplicate session is handy here)

Then connect with nc to port 4444 like this:

`nc localhost 4444`
You should see a ">" prompt. Type help for commands to use. For example:
```
> jtag names
jtag names
auto0.tap
> jtag init
jtag init
JTAG tap: auto0.tap tap/device found: 0x1f0f0f0f (mfg: 0x787, part: 0xf0f0, ver: 0x1)
> jtag init
jtag init
'jtag init' has already been called
> jtag arp_init
jtag arp_init
JTAG tap: auto0.tap tap/device found: 0x1f0f0f0f (mfg: 0x787, part: 0xf0f0, ver: 0x1)
```

Now, on you desktop computer you can run gdb, but it *has to be the arm gdb*. I didn't do this, but come back soon when I learn how gdb works, I will post an update. Here's the command I used, but I don't think it is doing what I expected:
```bash
gdb -ex "target remote 192.168.134.104:4444"
```
See the [gdb quick reference](http://refcards.com/docs/peschr/gdb/gdb-refcard-a4.pdf) for more commands. 

##I did not try to JTAG an arduino
A side-note as to why I didn't try to do this with an arduino:

From this link:
http://arduino.stackexchange.com/questions/3822/does-atmega-328-2560-chips-support-jtag-type-programmer-and-hardware-debugger

It appears you cannot use an ATMEGA328: > "The ATmegaXX8 does not support JTAG, but the ATmegaXX0, 'XX1, and 'XX4 do"

I also found this comment:

> If you want to debug ATMegas, you must stick to the Atmel tools - i.e. JTAGICE or AVR Dragon for a low cost options. 

> Mega328 doesn't have JTAG at all (only Atmel-specific DebugWire). The Megas which do have JTAG (e.g. ATMega32) use a proprietary variant of the commands that is not documented, so a generic JTAG adapter won't work. If you want to use AVRs, you are pretty much stuck with Atmel tools.

Here: http://www.eevblog.com/forum/microcontrollers/atmega328p-jtag-programmer-recommendation/

##Other references that I found useful:

* http://sourceforge.net/p/openocd/code/ci/master/tree/
* http://dangerousprototypes.com/2009/07/28/bus-pirate-self-test-guide/
* http://dangerousprototypes.com/docs/Bus_Pirate_I/O_Pin_Descriptions
* http://dangerousprototypes.com/docs/Bus_Pirate#JTAG_and_OpenOCD
* http://openocd.org/doc/doxygen/html/primerjtag.html
* https://michaldemin.wordpress.com/2010/02/27/how-to-buspirate-and-openocd/
* http://dangerousprototypes.com/docs/Bus_Blaster_OpenOCD_guide
* http://dangerousprototypes.com/docs/Bus_Pirate_JTAG_connections_for_OpenOCD
* https://www.ifixit.com/Teardown/Linksys+BEFSR41+Teardown/2957
* http://dangerousprototypes.com/forum/viewtopic.php?f=4&t=551&view=previous
* http://openocd.org/doc/html/Config-File-Guidelines.html
* http://cybermashup.com/2014/05/01/jtag-debugging-made-easy-with-bus-pirate-and-openocd/
* http://www.ljmsite.com/tech/Linksys_BEFSR41/
* http://www.jtagtest.com/pinouts/arm14
* http://stackoverflow.com/questions/5347962/how-to-connect-to-a-terminal-to-serial-usb-device-on-ubuntu-10-10
* http://bgamari.github.io/posts/2012-03-28-jtag-over-buspirate.html
* http://dangerousprototypes.com/docs/Practical_guide_to_Bus_Pirate_pull-up_resistors
* http://dangerousprototypes.com/forum/viewtopic.php?f=37&t=1979
* http://wiki.openwrt.org/doc/hardware/port.jtag#headers
* http://arduino.stackexchange.com/questions/3822/does-atmega-328-2560-chips-support-jtag-type-programmer-and-hardware-debugger
* http://www.libusb.org/

And this PDF file called "JTAG Debug – Everything you need to know":
* http://s3.mentor.com/public_documents/whitepaper/resources/mentorpaper_48601.pdf

##Comments?
If you have comments or suggestions, please leave a note on my [blog](http://gojimmypi.blogspot.com/2015/10/using-raspberry-pi-with-bus-pirate-as.html)

