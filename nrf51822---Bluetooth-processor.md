The nRF51822 is a Cortex-M0 microprocessor with 16/32K of RAM and 128K/256K of flash.

I also discovered some open-source software called [swddude](https://github.com/cbiffle/swddude) which can be used to program the nRF51822 using the SWD interface (2 wires). It is also possible to do semi-hosting using the SWD interface which would allow debug output from the nRF51822 to be collected by the CC3200.

[nRF5 SDK v12.1.0](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF5-SDK)