# **microSoundRecorder (microSR)**
## Description
The _microSoundRecorder_ is aimed to provide a small system for environmental sound monitoring and for bio-acoustic sound recording to be used with [Teensy 3.6](https://www.pjrc.com/store/teensy36.html) from PJRC

## The _microSoundRecorder_ supports 
different audio interfaces that are build in into the Teensy  
- ADC, ADC_Stereo
- I2S, I2S_32, I2S_QUAD 

The I2S_32 mode is a special interface for an improved acquisition of 24 bit MEMS microphones. All other interfaces are based on the standard PJRC [Audio Library](https://www.pjrc.com/teensy/td_libs_Audio.html)

## The _microSoundRecorder_ implements
- variable sampling frequency
- scheduled acquisition
- audio-triggered archiving
- single file / event archiving

## The _microSoundRecorder_ uses
* [Audio Library](https://www.pjrc.com/teensy/td_libs_Audio.html) from PJRC
* [SdFs](https://github.com/greiman/SdFs) from Bill Greiman, which needs to be downloaded
* modified queue object from the Audio library
* modified I2S input object from the Audio library for 24 bit I2S acquisition 

The sampling frequency of all supported devices can be modified. The modification is carried out during setup.
