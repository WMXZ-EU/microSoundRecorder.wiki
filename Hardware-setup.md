There are different possibilities to use the microSoundRecorder:

1.) with I2S MEMS microphones (tested with the ICS43434) --> ACQ == _I2S_32 [TESTED !]

2.) with microphones connected to the Teensy audio board --> ACQ == _I2S [UNTESTED !]

3.) with microphones connected to TWO Teensy audio boards for quad channel audio --> ACQ == _I2S_QUAD [UNTESTED !]

3.) by connecting microphones to the ADC inputs [UNTESTED !] 

_ADC_0 --> single ended ADC0

_ADC_D --> differential ADC0

_ADC_S --> stereo ADC0 and ADC1

Refer to the PJRC homepage for appropriate hardware biasing of the ADC inputs !

1.) I2S microphones (ICS43434 or ICS43432)

| T3.6 | -- | Mic1 | Mic2 | Mic3 | Mic4 |
| --- | --- | --- | --- | --- | --- |   
| GND | |     GND | GND | GND | GND |    
| 3.3V | |    VCC | VCC | VCC | VCC |    
Pin9    BCLK  CLK   CLK   CLK   CLK 
Pin23   FS    WS    WS    WS    WS  
Pin13   RXD0  SD    SD    --    --  
Pin38   RXD1  --    --    SD    SD  
GND           L/R   --    L/R   --
3.3V         --    L/R   --    L/R







