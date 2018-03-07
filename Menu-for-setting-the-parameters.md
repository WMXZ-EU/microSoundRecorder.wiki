The menu option can be used to set the time schedule and trigger parameters without having to reload the software every time you would like to alter on of the parameters. There are two different ways to enter the parameters into the Teensy, for both ways to work you would have to connect pin 3 of the Teensy to GND:

## __**1.) Serial monitor**__ 

* power up the Teensy by connecting to USB on PC

* open Serial monitor in Teensyduino

* now you can access a menu system to alter all the parameters

* to display all parameter values, enter 'a'

* to display one parameter, enter '?p', where p is the shortcut of the parameter (see table)

* to change a parameter, enter '!pVal', where p is the shortcut of the parameter and Val is the desired value 

* example to change the second acquisition window to 18-23h: enter '!318' and then '!423'

* when you are ready with your changes, enter 'xVal' to exit, where Val is the delay in minutes and 'x-1' will exit and start immediately  

* this is a table with detailed explanations of all the parameters and their shortcuts for the menu

//        case 'n': Serial.printf("%s\r\n",acqParameters.name);break;  // could be (unique) mac address




| PARAMETER | DEFAULT VALUE | DESCRIPTION | MENU SHORTCUT |
| --- | --- | --- | --- |
| time | -- | time of the Teensy RTC (real time clock) | t |
| date | -- | date of the Teensy RTC | d | 
| name | --- | for the filename: shortcut of a location etc. | n (not yet implemented) |
| --- | --- | --- | --- |
| T1, T2 | 0, 12 | first aquisition window (from T1 to T2) in Hours of day | 1, 2 |
| T3,T4 | 12, 24 | second aquisition window (from T1 to T2) in Hours of day | 3, 4 |
| on | 120 | acquisition time in seconds | o |
| ad | 120 | acquisition file size in seconds | a | 
| ar | 100 | acquisition rate, i.e. every ar seconds. If (ad < on) then continuous acquisition | r |
| --- | --- | --- | --- |
| thresh | 1<<5 | power SNR (signal-noise ratio) for detection = trigger | h |
| extr | 3750 | minimal extraction window = minimum recording time after trigger (measured in no. of audio blocks, 3750 is equivalent to 10secs of audio @48ksps) | m |
| inhib | 375 | after a file has been closed, inhibit follow-on secondary detections for a certain no. of audio blocks | i |
| win0 | 1000 | noise estimation window size for estimation of the SNR (in no of audio blocks) | w |
| win1 | 10000 | detection watchdog window, typically 10x win0 (in no of audio blocks) | s |
| nrep | 0 | interval between single noise-only blocks to be saved (nrep =0  indicates no noise-only archiving) (in no of audio blocks) | k |
| --- | --- | --- | --- |
| MUST_CLOSE | 0 | 0: event-triggered recording, -1: time-scheduled recordings (event-trigger is ignored) | not yet implemented |
| MQUEU | 550 | number of buffers in acquisition queue --> recommended to leave untouched ! | -- |
| MDEL | 10 | pre-trigger buffer size (128/fs each; 128/48 = 2.7ms each) | -- |


* in order to quit the menu and start the time scheduled or triggered acquisition, enter "x-1"



## __**2.) A specialized GUI**__
to be done
 

This is a comprehensive overview of all the parameters used in the software meant to be a more technical explanation. 

Most users probably change only very few of these and leave the others untouched.



By choosing certain parameters the recorded may be operated in two different acquisition and recording modes
* _scheduled acquisition and recording_ . Data acquisition and recording follows a predefined schedule. This is allows the recorder to be swiched-on during daily hours of interest. For the time being two recording periods during the day are possible, where the second recording period may extend over midnight. 
* _event triggered acquisition and recording_ . If the acquisition is running (.i.e. time scheduling permitting) data are recorded only if acoustic events occur. The initially implemented event detector is a Constant False Alarm Rate (CFAR) detector, that follows a simple 6dB/octave high-pass filter. 

By proper choosing the parameters a combination of scheduled and event triggered acquisition and recording may be implemented
