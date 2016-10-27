* [TI's SimpleLink CC3200-LaunchXL with Linux First Steps](http://azug.minpet.unibas.ch/~lukas/bricol/ti_simplelink/CC3200-LaunchXL.html)
* [CC3200 Development under Linux, with the sdk extracted](https://github.com/nqd/cc3200)
* [Tools & Software for SimpleLink WiFi](http://www.ti.com/ww/en/simplelink_embedded_wi-fi/tools_software.html)
* [SimpleLink WiFi cc3200 SDK](http://www.ti.com/tool/cc3200sdk)
  * note that you can install the executables under linux by using wine
* [uniflash for Windows/Linux](http://processors.wiki.ti.com/index.php/CCS_UniFlash_v3.4.1_Release_Notes)
* [cc3200tool - Open Source flashing tool](https://github.com/ALLTERCO/cc3200tool)
* [CC32xx Wiki](http://processors.wiki.ti.com/index.php/CC31xx_%26_CC32xx)

## Flashing using cc3200tool
* Under linux, run [cc3200-serial.sh](https://github.com/mozilla-sensorweb/sensorweb-firmware/blob/master/cc3200-serial.sh) (found in the sersorweb-firmware repository). This will install a file called 49-cc3200.rules into /etc/udev/rules.d, and cause /dev/ttyUSB0 and /dev/ttyUSB1 to be created.
* sudo pip install git+git://github.com/ALLTERCO/cc3200tool.git
* You can now flash using:
```
cc3200tool -p /dev/ttyUSB1 --sop2 ~dtr --reset prompt write_file ./exe/blinky.bin /sys/mcuimg.bin
```
* When prompted, connect a jumper (I borrowed the one connecting VCC to P58) on SOP2, and press RESET on the board, and then press ENTER back in the cc3200tool prompt.
![Photo showing SOP2 and RESET](https://github.com/mozilla-sensorweb/sensorweb-wiki/blob/master/photos/CC3200-SOP2.jpg)
* Once the image has finished flashing, remove the SOP2 jumper and press RESET again. The image you just uplaoded should now be running.