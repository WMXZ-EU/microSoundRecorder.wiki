There are different possibilities to use the microSoundRecorder:

1.) with I2S MEMS microphones (tested with the ICS43434) --> ACQ == _I2S_32 [TESTED !]

2.) with microphones connected to the Teensy audio board --> ACQ == _I2S [UNTESTED !]

3.) with microphones connected to TWO Teensy audio boards for quad channel audio --> ACQ == _I2S_QUAD [UNTESTED !]

3.) by connecting microphones to the ADC inputs [UNTESTED !] 

_ADC_0 --> single ended ADC0

_ADC_D --> differential ADC0

_ADC_S --> stereo ADC0 and ADC1

Refer to the PJRC homepage for appropriate hardware biasing of the ADC inputs !
