### Teensy 3.6, 96MHz, voltage fed by micro-USB 5V


### Current consumption, measured by cutting Vusb & Vin and inserting a quality (micro)-Ampmeter (DVM UT61E)[Frank DD4WH, 2018_03_18]

_**Hibernate**_: 0.15mA = 150.3µA with peaks of up to 0.5mA = 500µA

_**Booting after hibernation**_: peak currents up to 381mA (for a very short time: fractions of a second)!

_**No SD card inserted = error**_: 41mA

_**Recording and writing to the SD card**_: about 52mA, fairly variable: with measured minimum peaks of 28mA and maximum peaks up to 112mA (with peak function of DVM)

_**Audio buffering without writing to SD card**_: 32mA


What does that tell us:

* we can expect a mean current of 60-70mA when recording to SD

* hibernation mean current should be < 2mA (when waking up every 60sec)

* with a 50% (recording/not recording) time scheduled duty cycle (equivalent to 36mA mean current consumption) we should expect a _**battery life time of about 360 hours = 15 days**_ with a small USB power bank of 13000mAh --> a conservative prediction

* for triggered recording schemes with 50% recording/50% buffering we should expect ((70mA+32mA)/2) = 51mA on average, which means a predicted _**battery life cycle of 13000mAh/51mA = 255hours, which is 10 days**_

All values predicted from current measurements in the lab, not yet validated in the field. 


### Field test

Recording was achieved for nine days with a USB powerbank with 13000mAh. After that the power bank was empty.

Recording scheme was:

* Recording windows: 03:00h to 10:00h and 17:00h to 24:00h --> 7h + 7h = 14h window

* Recording times inside these windows: 2 x 1min and 3min pause --> 24min recording per hour 

--> RECORDING: 9 days * 14h * 24min = 3024min = 50 hours and 24min of recording

--> STANDBY/HIBERNATION:   9 days * 10h * 60min = 90 hours of standby

That would correspond to 90 hours * 2mA = 180mAh for HIBERNATION and
50.4 hours * 80mA = 4000mAh

Comparing with the above measurements, the power bank should allow more than triple the time.

There are two possibilities to explain that:

1. the average power consumption with that recording scheme is considerably higher than expected

2. the USB power bank has a considerably lower capacity than 13000mAh

