### Signal-to-noise-ratio

**__microSoundRecorder based on Teensy 3.6 @96MHz F_CPU without audio board using one ICS43434 digital microphone:__**

* imported the recorded mono WAV-file into audacity [16-bit, little endian, mono, 48000ksps sample rate]
* highpass filtered the file [cutoff frequency 150Hz, 48dB/octave]
* loudest signal has an amplitude of about 1 without audible clipping/distortion
* noise/weakest signal at an average amplitude of about 0.0007
* 1 / 0.0007 = 1428
* 20 * log (1428) = 63dB SNR
* this is very close to the physically achievable SNR of the microphone, which is given in the datasheet as 65dBA

--> so my conclusion would be that with the ICS43434 the microSoundRecorder records everything that the ICS43434 is able to pick up.