Tracy Allen wrote an excellent article: [De-construction of the Shinyei PPD42NS dust sensor](http://takingspace.org/wp-content/uploads/ShinyeiPPD42NS_Deconstruction_TracyAllen.pdf) which describes how the sensor works and includes a schematic.

Pinout:

Pin | Function
:--: | :---
1  | Ground
2  | P2 (output)
3  | 5V
4  | P1 (output)
5  | Threshold voltage for P2

Pin 5 is closest to the corner of the board (and there is a 5 printed on both sides of the board near pin 5). Note that the color codes of the 5 cable wire I got with my sensor don't match up with the sensor (i.e. Black isn't ground and red isn't 5V).

The P1 output is used to measure particles between 1um and 10um.
The P2 output (with the threshold pin unconnected) is used to measure particles between 2.5um and 10um.

Datasheets / Information
* [Seeed Studio](http://www.mouser.com/ds/2/744/Seeed_101020012-838657.pdf)
* [Grove](http://wiki.seeedstudio.com/wiki/Grove_-_Dust_sensor)
* [Building Pickle - the networked PM2.5 monitor - Part 1](https://indiaairquality.com/2014/09/28/building-pickle-the-networked-pm2-5-monitor-part-1/)
* [Building Pickle Jr. – the low-cost networked PM2.5 monitor - Part 2](https://indiaairquality.com/2014/12/14/building-pickle-jr-the-low-cost-networked-pm2-5-monitor-part-2/)
* [Measuring the Pickle Jr. – a modified PPD42 with an attached fan.](https://indiaairquality.com/2014/12/14/measuring-the-pickle-jr-a-modified-ppd42-with-an-attached-fan/)
* [Testing the Shinyei PPD42NS](http://irq5.io/2013/07/24/testing-the-shinyei-ppd42ns/)
