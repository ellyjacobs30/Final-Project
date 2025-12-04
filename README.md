The purpose of this device is to make the LED light turn on when something is within 10cm of the HC-SR04 distance sensor device. To create this, you will need your Raspberry Pi unit, a breadboard, an HC-SR04 distance sensor, one LED light, one resistor, and six wires.


Step One: Plug the LED into the breadboard (I used column j, spaces 23 and 24). Insert the resistor into column e space 24 and column g space 24. Add a wire in column d space 24 then the other end into GPIO 16 on the raspberry pi. Add another wire on your breadboard in column i space 23 and the other end into 20 GND on the raspberry pi. 
![Image](https://github.com/user-attachments/assets/2bac6373-9238-4e2a-9b5b-abbc9ba82c75) 
Connect 4 wires into the distance sensor. 
![Image](https://github.com/user-attachments/assets/a4ce3398-2adb-40b4-893b-5e2924ec137e) 
Connect the first wire from the distance sensor onto the raspberry pi on 5V. The next wire will be plugged into GPIO14 on the Raspberry pi and the wire after will be plugged into GPIO 15. The last wire will be plugged into GND 14 on the Raspberry pi. 
![Image](https://github.com/user-attachments/assets/934f8b4c-6814-4c16-8e4c-68caa84b0f5f) 
This is the code you will use to make the light turn on when the distance senor senses something 10cm or less away and it will tun off if there is nothing there.  

<img width="767" height="442" alt="Image" src="https://github.com/user-attachments/assets/30fc30ba-c265-45c6-b859-48e5919854b7" /> 
