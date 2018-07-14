### Signal-to-noise-ratio

**_Audio application: microSoundRecorder based on Teensy 3.6 @96MHz F_CPU without audio board using one ICS43434 digital microphone:_**

* imported the recorded mono WAV-file into audacity [16-bit, little endian, mono, 48000ksps sample rate]
* highpass filtered the file [cutoff frequency 150Hz, 48dB/octave]
* loudest signal has an amplitude of about 1 without audible clipping/distortion
* noise/weakest signal at an average amplitude of about 0.0007
* 1 / 0.0007 = 1428
* 20 * log (1428) = 63dB SNR
* this is very close to the physically achievable SNR of the microphone, which is given in the datasheet as 65dBA

--> so my conclusion would be that with the ICS43434 the microSoundRecorder records everything that the ICS43434 is able to pick up.

--> With RC filtering of the 3.3V line of the Teensy (100µF, 1kOhm), we can achieve 65dB of SNR without highpass filtering the recordings ! The low frequency noise is gone with that RC filter of the supply voltage of the mic.



**_Ultrasound application: microSoundRecorder based on Teensy 3.6 @96MHz F_CPU without audio board using one analog MEMS ultrasound microphone SPU0410LR5H-QB with a 41dB low noise preamp and the 0.6 Volts biasing circuit for the internal ADC:_**

* imported the recorded mono WAV-file into audacity [16-bit, little endian, mono, 48000ksps sample rate]
* highpass filtered the file [cutoff frequency 1500Hz, 48dB/octave] --> we are interested in ultrasound !
* loudest signal has an amplitude of about 0.06 without audible clipping/distortion
* noise/weakest signal at an average amplitude of about 0.0004
* 0.06 / 0.0004 = 150
* 20 * log (150) = 43.5dB SNR

This is not ideal, but is in the typical range of such setups, ie. compare our figure of 43dB with the figures measured here with commercial alternatives to the microSoundRecorder:

https://www.openacousticdevices.info/audio

So, as a conclusion, we should improve our hardware setup by using more power supply filtering, but finally it will be very hard to improve the SNR considerably.

EDIT (2018_07_04): 
With more filtering of the supply voltage, we could improve the SNR for analog ultrasound mic recordings to larger than 50dB, which is quite satisfying and competitive in comparison with commercially available ultrasound recorders.
