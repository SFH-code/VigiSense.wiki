The desired result is to provide power by both embedded rechargable battery and input source.

This part is organized by a independent PCB. In I2C design, it promises the feedback signal to the Rpi, which makes it possible to detect the battery information.


The function of PCB should contain: low-voltage protection, charge detection, estimation on battery, and power supply for at least 3.3V3A or 5V2.1A.
Due to security issues, power input on Rpi should be suspended. 