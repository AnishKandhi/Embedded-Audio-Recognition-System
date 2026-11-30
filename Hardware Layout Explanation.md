**ESP32 + I2S Mic Wiring Schematic**

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/9cfd78fb-f9b5-4319-a7e8-d2395d6bbc4a" />

The I2S protocol contains 6 pins, including WS, SCK, SD, VCC, GND, and L/R, each connecting to an ESP32 GPIO pin.

**WS** (**Word Select**) = A 1-bit long wire; Determines which channel (wire/time-slot) the next bit will be placed in. If WS = 0 (low voltage), the next bit will be in the left channel. If it is 1 (high voltage), the bit will be put in the right channel.
The WS keeps toggling according to the SCK, once enough bits have filled the time slot.

**SCK** (**Serial Clock**) = A 1-bit long wire; Determines when each bit is placed into the SD, and when each bit is read by the ESP32. I like to think of it like a digital metronome. It keeps toggling 
between 0 (low voltage) and 1 (high voltage) on each clock cycle, creating rise and fall edges.
The voltage in the SD (bit) is changed by the I2S microphone when the edge of the SCK is detected and read by the ESP32 on the other edge as the signal propagates down the wire, 
so the readings are synchronized with the bit clock. The ESP32 sends signals to toggle the SCK and drive the clock cycles.

**SD** (**Serial Data**) = SD is another 1-bit data wire; It contains the actual data bit part of the audio sample that is read by the ESP32. The bit changes according to the voltage on the wire,
with 1 = high voltage, and 0 = low voltage. When the SCK toggles between 0 and 1, the I2S mic also updates the voltage in the SD to reflect the next bit (0/1). This change in voltage creates an electromagnetic field that 
propagates the electrical signal across the wire to the ESP32. On the falling clock edge (as SCK goes from 1 to 0), the ESP32 reads the bit.

**GND** (Ground) = Provides a reference voltage so the ESP32 can calibrate the voltage it reads from the SD part of the I2S.

**VCC** (3V3) = Provides the I2S mic with 3.3 volts of power from the ESP32.


<img width="900" height="458" alt="image" src="https://github.com/user-attachments/assets/c216ae16-0e62-4460-9173-4e23f35170a6" />

This is what the electrical signals look like on each pin during repeated clock cycles. The SD & WS voltages depend on SCK.

<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/4756424a-2fde-454d-8e6d-6f224f347e64" />

The header pins were initially unsoldered, so I soldered them on so that the electrical signals were stable.

https://drive.google.com/file/d/1-4YUlw2xJWQXYEVbUdON6hSCL6V376m8/view?usp=sharing

Here is a video of me soldering the header pins onto the PCB.

<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/54b34337-d046-44b7-8feb-2eb77da1e79d" />


<img width="2880" height="2160" alt="image" src="https://github.com/user-attachments/assets/5da75172-b0e8-4315-83b1-2317e2312747" />

I made sure to split the I2S microphone over the ravine, since the I2S had 3 pins on top and 3 pins on the bottom. If the top 3 were not disconnected from the bottom 3, running a jumper wire for one would connect both 
and cause a short circuit.

**Deadbolt Construction**

I used a 6 x 6 inch square of cardboard as the baseboard, 3 6 x inch rectangles of cardboard to make the deadbolt, and 2 3x3 inch squares to make the tunnel for the deadbolt. 

<img width="2880" height="2160" alt="image" src="https://github.com/user-attachments/assets/e896c3d8-b6a9-4b57-82b2-bb7bff30a396" />

I first superglued the 3 rectangles of cardboard together to make a simple deadbolt.

<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/711fab5b-961b-495c-8be5-747c2c112605" />

I then wrapped the 3 x 3 squares on opposite sides of the deadbolt so it fits snugly but does not cause friction as the bolt moves. 

**Servo Connection & Powering**

To connect the SG90 servo so it can linearly slide the deadbolt, I used a paperclip.

<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/f9876841-6006-42c0-a601-cc273007a24d" />

I first slid the paperclip through the servo hole and bent it into a hook so it does not slide right back out. I then poked a hole in the deadbolt and attached the paperclip in that gap. I also 
pushed it into the walls of the bolt so the clip can tightly exert a force on the lock.

https://drive.google.com/file/d/1nLhKvc-E4FIeM5dhUG7uA_gridfDomhf/view?usp=sharing
Here is a video of me testing out a servo location.

After some trial & error, I was able to position the servo in the exact spot where it can move the deadbolt the maximum distance. If I move it to the right, the paperclip will clash with the tunnel. 

To connect the servo to my ESP32 and power it, I connected the yellow wire to GPIO pin 22. To establish a common ground between the servo, battery holder, and ESP32, I routed the ESP32 GND pin to the 
(-) power rail on the board, and connected the brown wire on the servo and the black wire on the battery holder to that rail. I also connected the red wire (power wire) of the servo to the red wire of the battery
holder, so the AA batteries can power the servo directly. Powering the servo from the 5V pin on the ESP32 would cause it to brown out.

<img width="2160" height="2880" alt="image" src="https://github.com/user-attachments/assets/888d4edb-ce67-4b8a-84d0-7d602f3e1bb0" />

