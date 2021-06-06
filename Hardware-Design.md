## Block Diagram 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/SDR_Block_Diagram.png) 

The block diagram was designed to help us get a better understanding of all the portions that needed to be designed for this project. Given that we had the benefit of seeing what other groups had previously worked on, figuring this out was relatively simple even though it does not fully match our final design.

## Bandpass Filter 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Schematic_Butterworth_Bandpass_Filter.png)
The bandpass filter was partially based on the work done previously by [Caleb Froelich](https://github.com/froeca) and [Konrad McClure](https://github.com/KonradMcClure). We used the same tool that they used, [rf-tools](https://rf-tools.com/lc-filter/), to calculate the necessary values for a 3rd-order Butterworth bandpass filter for a lower cutoff frequency of 10 MHz and an upper cutoff frequency of 16 MHz. The number of turns for the toroids was determined to be 3nH per turns^2 for the Ts7-6 and 4nH per turns^2 for the T50-6. The 2.15V voltage bias part on the end is used to center the incoming frequency between the maximum and minimum Tayloe Mixer input values, which adds noise, but we ultimately determined that having that part is more useful here. 
Calculations: ![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Bandpass_Filter_Calculations.png)
  
## Instrumentation Amplifier 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Schematic_Instrumentation_Amplifiers.png)
The instrumentation design is very similar to the [Caleb](https://github.com/froeca) and [Konrad](https://github.com/KonradMcClure) design, but some small changes include: (I think there were some small changes but I don't remember them right now so this is a placeholder)

## Tayloe Mixer 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Schematic_Tayloe_Mixer.png)
The Tayloe mixer design is very similar to the [Caleb](https://github.com/froeca) and [Konrad](https://github.com/KonradMcClure) design, but some small changes include: (I think there were some small changes but I don't remember them right now so this is a placeholder)

## Voltage Smoother 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Schematic_Voltage_Smoother.png)

## Local Oscillator 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Schematic_Si5351_Local_Oscillator.png)

## Voltage Converter 
![](https://github.com/pricna/Software-Defined-Radio-Receiver/blob/main/Images/Schematic%20Sections/Schematic_Adafruit_Voltage_Converter.png)
