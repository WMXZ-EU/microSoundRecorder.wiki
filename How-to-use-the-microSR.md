The software implements different criteria to decide when and how long to record the audio from the microphones. It implements the following decisions in the order given below:

Time-scheduled recording
1.)	Does the real time clock RTC from the Teensy indicate that the time is inside the given acquisition windows?
•	T1,T2; // first aquisition window (from T1 to T2) in Hours of day
•	T3,T4; // second aquisition window (from T1 to T2) in Hours of day
•	If yes, goto 2.), if no, go to sleep and wake up in the next acquisition window
2.)	The recorder records according to the preset schedule acquisition parameters:
•	on	// acquisition on time in seconds
•	ad	// acquisition file size in seconds
•	ar	// acquisition rate, i.e. every ar seconds (if ar < on then continuous acquisition takes place)
 


Triggered recording:
1.)	Does the real time clock RTC from the Teensy indicate that the time is inside the given acquisition windows?
•	T1,T2; // first aquisition window (from T1 to T2) in Hours of day
•	T3,T4; // second aquisition window (from T1 to T2) in Hours of day
•	If yes, goto 2.), if no, go to sleep and wake up in the next acquisition window
2.)	The recorder listens to the sound from the microphones and calculates the SNR (signal-noise-ratio). If the SNR exceeds the preset threshold (SNIP_parameter thresh), goto 3.), else go back to 1.)
3.)	Open a file, write the header to the SD card and start recording the audio to the SD card.
4.)	Recording is continued for the preset minimum extraction window (SNIP_parameter extr)
5.)	Has the preset acquisition file size ad (acquisition file size in seconds) been reached? If yes, close the file and goto 1.), else goto 6.)
6.)	If the SNR is higher than the threshold, goto 4.), else goto 7.)
7.)	Close the file on the SD card
8.)	Goto 1.)
9.)	
