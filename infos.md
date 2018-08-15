**Cameras**    
two Sharx SCNC3924 (HD)   
https://www.sharxsecurity.com/demo_page.html   
https://www.sharxsecurity.com/images/SCNC3924_summer2018_rotary.jpg   

One Sharx SCNC3606 watching the BB (VGA).    

Cameras might smear too much because of long shutter exposure. Cameras with short shutter time are expensive.    
Cameras will be polled by CSS or LZ.    
They can be set to send snapshots etc.


while solar charging:
The 12V input to the DC/DC converter had 60mV (pp) noise.
The 5V output of same DC/DC converter was 300uV (while solar charging and also switching to (a lower voltage) DC power supply).
The 5V might be a bit more noisy at the pins of the Mega, but surely way below the 4.8mV 1 bit resolution of the ADC.
