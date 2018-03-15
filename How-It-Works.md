**How It Works**

First, there is a 1/4" instrument cables that runs from the output jack of my guitar to the 1/4" input jack of my circuit. This jack is wired to ground and one of the center pins on the DPDT push button. The signal is then sent to the first of two operational amplifiers in the chip. This amplifies and inverts the guitar signal, and then this signal is sent to the volume potentiometer and to the Arduino Uno via PWM. Next, it is sampled and manipulated by the code in order to clip the signal causing distortion. The resulting wave is then sent out of the Arduino to another potentiometer which controls the mix of the gain with the original signal, which occurs in the second operation amplifier package in the chip. There is a third potentiometer that controls how much distortion or clipping is added to the original signal. Once the signal is re-inverted it is finally sent out of the 1/4" output jack which is then wired to the guitar amplifier which outputs the final sound. 

_Final Design_

![](https://github.com/15dulaneya/Guitar-Pedal/blob/master/20180314_224438.jpg)

_Schematic_

![](https://github.com/15dulaneya/Guitar-Pedal/blob/master/schematic2.jpg)

