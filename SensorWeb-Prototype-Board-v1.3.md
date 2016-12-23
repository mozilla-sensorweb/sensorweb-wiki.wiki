#Description
The main processor (big silver square labelled M2 in the photo) is a [TI CC3200](http://processors.wiki.ti.com/index.php/CC31xx_%26_CC32xx) which includes 256K of RAM and a serial flash for storing the code. There is also an [NRF51822 Bluetooth Processor](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF51822) (the small silver square just above the cc3200 labelled M1) processor which includes 128K flash and 16K RAM.

The left side of the board is detachable and includes the JTAG and USB-serial functionality. The top right corner is a [TI HDC1080](http://www.ti.com/product/HDC1080) temperature/humidity sensor (U1), and the white connector (J12) goes to an off-board [Shinyei PPD42 Particle Sensor](http://www.shinyei.co.jp/stc/eng/optical/main_ppd42.html)

#Prototype Board
![SensorWeb Prototype Board v1.3](https://raw.githubusercontent.com/mozilla-sensorweb/sensorweb-wiki/master/photos/Prototype-Board-v1.3.jpg)

#Board Schematics
* [Page 1 - USB Serial & JTAG](https://github.com/mozilla-sensorweb/sensorweb-wiki/raw/master/schematics/v1.3/Mozilla%20Air%20Quality%20Monitor%20v1.3%20sheet%201.pdf)
* [Page 2 - Processors (cc3200 and nrf51822)](https://github.com/mozilla-sensorweb/sensorweb-wiki/raw/master/schematics/v1.3/Mozilla%20Air%20Quality%20Monitor%20v1.3%20sheet%202.pdf)
* [Page 3 - Sensors/LEDS (PPD42, and HDC1080)](https://github.com/mozilla-sensorweb/sensorweb-wiki/raw/master/schematics/v1.3/Mozilla%20Air%20Quality%20Monitor%20v1.3%20sheet%203.pdf)