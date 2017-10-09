please move this from wiki to where you see fit.

Hi all,
here is the list I ask you to please implement if possible, with priority top down.
You can move their priorities around if you want.

A) Power management

B) Batch Data saving.  
Data will still be collected each minute and can be saved from (5) minutes to hours (? if xmission fails?).  
At nights or during power saving modes etc., only weather data needs to be saved.  
If there is space for one byte, voltage of the battery would be really great.  
For voltage we would need only one byte (hex, 1-254 each digit = two millivolts).   
The voltage from battery should be subtracted by 10V, and the rest is represented with 1-254 (10.02V...15.08V)  
"0" means the battery is below 10V.   
Anything above 12.55V is 255.  

Lance came up with a nice compression which saves much space.  

We could also use the RAM of the RTC  
http://www.ebay.com/itm/RTC-Real-Time-Clock-Memory-Module-For-Arduino-DS3231-AT24C32-IIC-Precision-/141135165489  
https://edwardmallon.wordpress.com/2014/05/21/using-a-cheap-3-ds3231-rtc-at24c32-eeprom-from-ebay/  

I also offer to put in an SD Card or an FRAM if needed (prefer not to, but just in case...)  
https://www.adafruit.com/product/1895  
https://www.adafruit.com/product/1897    

C) batch data transmissions  
This routine gets called for sending saved data. It sends all accumulated data until empty.  
Data can be from nights (each hour), or during power saving modes (each 5 minutes).  
And while everything is turned on already, all "other" current data (temperatures (BME's), current/voltage (INA's) etc should be sent also.  

D) use ping before transmission  
Some "Ping" checking should be done before starting transmissions.  
In case no ping replies, (LZ is down or object in path etc), abort pings and that transmission after 20 seconds.  
Save that data (maybe just the important stuff like weather data) and try to retransmit next minute.  

E) add temperature emergency shutoff  
Hibernation (P0, see wiki) mode if temperature goes above 50C  
low power mode P1 if temperature is above 40C  
reduce CC if temperature goes above 35C (like 350mA?)  

F) Extend morning "on" time to 1h before sunrise again.  

G) Move BME's C (thank you Lance for the BME's C!) into RTC temp slot, use current BME C for your F?  
This is just for internal temperature until the CameraBox is hooked up.  
Or please put BME C right into it's designated ("internal temp") spot.  

H) Dja will do this...  
software debouncing  
capable to handle weird Reed relays' behaviour. 
I will add some RC constant for now, but from what I understood, does the current software not account for the "release" bounces, so RC wouldn't help there.  
I hooked it all up to my scope and was quite suprised, it is very different than I anticipated.  
The "on" time, where the Reed is shorted by a magnet, is 120 Degrees, and "off" only ca 60!  
Being connected to ground, that means that it is "LOW" for 120 degrees, and "HIGH" for 60.  
I rechecked with the two spares I have, same thing.  
So the "HIGH" pulse is what we need to focus on, and debounce softwarewise accordingly ("release" bounces first).  

If interrupt can change polarity of flank that's the best approach. 
Enable high going flank interrupt, when interrupt happened, disable interrupt right away, wait 10msec.  
Enable low going flank interrupt, when interrupt happened, disable interrupt right away, wait for 10msec
Please also turn off the internal pull-up (if it was on), as it would screw up the RC circuit.  

I) self test  
check of all peripherals and a few rotations of vane and speed.   
This is for Marshall.  
Right now, several separate programs have to be flashed just to check some specific peripherals.  
Would be great if there would be a stripped down WX program with self tests.  


J) use non-blocking i2c, several (soft) i2c  
If power to the sensors is low, the program gets stuck right now and never recovers, even if voltage goes up again.  
Use a separate (soft) i2c bus for the RTC (only).  
Use a separate (soft) i2c bus for the external sensors/stuff.  
Use internal i2c bus for internal stuff, but use non-blocking library.  

K) Try out a remote update via remote reset, maybe while Michal or Jimmy are around the MWX.  
Just to see how it might work..  
During day, start pinging MWX from MarshPi.   
Issue the remote reset.  
Time of no replies to pings should be just a few seconds, after which the TFTP can be started.  
M will continue after 10 seconds of not receiving any TFTP.  

L) add temperature emergency shutoff  
Hibernation (P0, see wiki) mode if temperature goes above 50C  
low power mode P1 if temperature is above 40C  
reduce CC if temperature goes above 35C (like 350mA?)  

M) Soft-Pboot. Since Rel2 and Rel4 and U won't be under the Pboot control anymore, they must be turned off/on by the M each 12/24 hours.  




[CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB] 
Once CameraBox [CB] is installed:

[CB]1) state after Pboot.   
All 12V peripherals (except U) will be turned off during a reset or Pboot!!  
Pboot was not designed to be each hour and cannot keep track of the on/off state of the peripherals (U, Cameras, speed display etc) during/after the 5V hourly Pboots.  
The M holds and controls the on/off state of those peripherals, and must save them and reapply them after a Pboot (like with the U and Eth currently).  

Note:  
Cameras can be turned on by the intrusion radar directly (and will then stay on during Pboots).  

[CB]2) turn on/off cameras  
by time and/or WX condition? See also power management.  

[CB]3) Sense the radar/alarm   
Cameras will be hardwired to radar to turn on, and that incident should be recorded by timestamp or even via text.   
Makes checking if something happened much easier.  

[CB]4) Speed display (Ken?)  
Briefly display the max and min speed (during the last 5 minutes with 7 segments + dots) and the actual speed.  
Not sure how this should be, still open.    
[CB] [CB] [CB] [CB] [CB] [CB] [CB] [CB]   



DONE DONE DONE DONE DONE DONE DONE DONE DONE   
0) DONE - smoothing of both INA219 current PWM signals, voltage maybe also. Lance is kindly helping with that already.   smoothing is needed for the (already implememnted but not tested) 350mA  emergency shutoff to work. The 350mA emergency shutoff is crutial please.  

B) DONE - change the "PIN_SOLAR_DISABLE" polarity
const byte PIN_SOLAR_DISABLE = 16;    // Solar panel control; disconnected=LOW
const byte SOLAR_DISABLED = LOW;  // jjj

change to "input" instead of setting pin "high"
// const byte SOLAR_ENABLED = HIGH;  // jjj Pin must be set to input

void enableSolar() {
  Serial.println("Solar panel ENABLED via enableSolar();");
  pinMode(PIN_SOLAR_DISABLE, INPUT);           // leaves Solar Panel connected (on) by default
}


change Ubiquiti time delay to 25 seconds (variable please if space etc.)
void enableEthernet() {
  pinMode(PIN_UBIQUITI_DISABLE, OUTPUT);                 // turns Ubiquiti on by default pullup
  digitalWrite(PIN_UBIQUITI_DISABLE, UBIQUITI_ENABLED);  // turns Ubiquiti on

  // Ubiquiti takes 30 seconds to turn on and Ethernet takes 5; try to make them ready at the same time
  // This a poor way to accomplish this task; better would be to ping
  for (int i=0; i<25; i++) {
    wdt_reset();
    delay(1000);
  }

I) DONE U takes 64 seconds to respond to pings after power boot!
make a ping test with MarshPi Scratch this, won't work, the Ubiquiti is now hardwired to stay on during Pboots. So it is ready for remote updates right after a reset.

C) DONE but untested - prepare/setup remote updates at AJX
https://github.com/codebndr/Ariadne-Bootloader
setup TFTP so it won't serve/upload the program anymore after it did that once successfully.

E) DONE but untested and suboptimal - add remote resetting through a simple web server
After TFTP is prepared for updates, we need to initiate a remote reset to give the bootloader the chance to download the new program via TFTP.
details 
https://github.com/codebndr/Ariadne-Bootloader

P) DONE - Cosmetics serial string formatting

Q) DONE - multiply current by two, I won't have time to calibrate and do all that stuff. *2 is good enough.


