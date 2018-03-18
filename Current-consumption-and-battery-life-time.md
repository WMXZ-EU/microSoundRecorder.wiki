Teensy 3.6, 96MHz, microAudioRecorder

### Voltage fed by micro-USB 5V

### Current consumption, measured by cutting Vusb & Vin and inserting a quality (micro)-Ampmeter (DVM UT61E)

_**Hibernate**_: 0.15mA = 150.3µA with peaks of up to 0.5mA = 500µA

Booting after hibernation: peak currents up to 381mA (for a very short time: fractions of a second)!

No SD card inserted: 41mA

Recording: about 52mA, fairly variable: with measured minimum peaks of 28mA and maximum peaks up to 112mA (with peak function of DVM)

Audio buffering without writing to SD card: 32mA


What does that tell us:

* we can expect a mean current of 60-70mA when recording to SD

* hibernation mean current should be < 2mA (when waking up every 60sec)

* with a 50% (recording/not recording) time scheduled duty cycle (equivalent to 36mA mean current consumption) we should expect a battery life time of about 360 hours = 15 days with a small USB power bank of 13000mAh --> a conservative prediction

* for triggered recording schemes with 50% recording/50% buffering we should expect ((70mA+32mA)/2) = 51mA on average, which means a predicted battery life cycle of 13000mAh/51mA = 255hours, which is 10 days 