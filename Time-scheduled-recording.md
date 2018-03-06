The software implements different criteria to decide when and how long to record the audio from the microphones. For time scheduled recordings, it implements the following decisions in the order given below:

**1.)	Does the real time clock RTC from the Teensy indicate that the time is inside the given acquisition windows?**

* T1,T2; // first aquisition window (from T1 to T2) in Hours of day
* T3,T4; // second aquisition window (from T1 to T2) in Hours of day
* If yes, goto 2.), if no, go to sleep and wake up in the next acquisition window

**2.)	The recorder records according to the preset schedule acquisition parameters:**
* on	// acquisition on time in seconds
* ad	// acquisition file size in seconds
* ar	// acquisition rate, i.e. every ar seconds (if ar < on then continuous acquisition takes place)
 
![time scheduled rec](https://user-images.githubusercontent.com/14326464/37034164-a6c89d4a-2148-11e8-9a28-537a59a09141.jpg)
**fig 1** - Time scheduled recording parameters. BLUE - RECORDING TIME, ORANGE - NO RECORDING