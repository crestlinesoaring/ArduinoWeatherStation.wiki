please move this from wiki to where you see fit.

Hi all,
here is the list I ask you to please implement if possible, with priority top down.
You can move them around if you want.

The few changes in B) I made already in Lance's lates code (I called it L14aB1), but it is not on github, please add there if possible.

0) smoothing of both INA219 current PWM signals, voltage maybe also. Lance is kindly helping with that already. smoothing is needed for the (already implememnted but not tested) 350mA  emergency shutoff to work. The 350mA emergency shutoff is crutial please.

A) Power management

B) change the "PIN_SOLAR_DISABLE" polarity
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


C) prepare/setup remote updates at AJX
https://github.com/codebndr/Ariadne-Bootloader
setup TFTP so it won't serve/upload the program anymore after it did that once successfully.

E) add remote resetting through a simple web server
After TFTP is prepared for updates, we need to initiate a remote reset to give the bootloader the chance to download the new program via TFTP.
details 
https://github.com/codebndr/Ariadne-Bootloader


D) software debouncing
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

F) add temperature emergency shutoff
Hibernation (P0, see wiki) mode if temperature goes above 50C
low power mode P1 if temperature is above 40C
reduce CC if temperature goes above 35C (like 350mA?)

G) self test
check of all peripherals and a few rotations of vane and speed. This is for Marshall. Right now, I flash several separate programs to check just some specific peripherals.
Would be great if the actual WX program had some built in self test on demand, like when a pushbutton is pressed during power up.


H) use ping before transmission
Some "Ping" checking should be done before starting transmissions.
In case no ping replies, (LZ is down or object in path etc), abort pings and that transmission after 20 seconds.
Save that data (maybe just the important stuff like Lances' night times) and try to retransmit next minute.


I) make a ping test with MarshPi
Scratch this, won't work, the Ubiquiti is now hardwired to stay on during Pboots.
So it is ready for remote updates right after a reset.


J) nightly Data saving.
Only weather data needs to be saved during nights/low power modes etc.
If there is space for one byte, voltage of the battery would be great.
For voltage we would need only one byte (hex, 1-255 each digit = one millivolt). 
The voltage from battery should be subtracted by 10V, and the rest is represented with 1-255. 
"0" means the battery is below 10V. 
Anything above 12.55V is 255.

Lance came up with a nice compression which saves much space.

We could also use the RAM of the RTC
http://www.ebay.com/itm/RTC-Real-Time-Clock-Memory-Module-For-Arduino-DS3231-AT24C32-IIC-Precision-/141135165489
https://edwardmallon.wordpress.com/2014/05/21/using-a-cheap-3-ds3231-rtc-at24c32-eeprom-from-ebay/

I also offer to put in an SD Card or an FRAM if needed (prefer not to, but just in case...)
https://www.adafruit.com/product/1895
https://www.adafruit.com/product/1897


K) hourly data transmissions
This routine gets invoked when sending saved data at nights (each hour), or during power saving modes.
And while everything is turned on already, all "other" current data (temperatures (BME's), current/voltage (INA's) etc should be sent also.

L) turn on/off cameras
by time and/or wX condition? See also power management.

M) Sense the radar/alarm 
Cameras will be hardwired to radar to turn on, and that incident should be recorded by timestamp or even via text. 
Makes checking if something happened much easier.

N) Speed display (Ken?)
Briefly display the max and min speed (during the last 10 (?) minutes with 7 segments + dots) and the actual speed.
Not sure how this should be, still open.

O) use non-blocking i2c, several (soft) i2c
If power to the sensors is low, the program gets stuck right now and never recovers, even if voltage goes up again.
Use a separate (soft) i2c bus for the RTC (only).
Use a separate (soft) i2c bus for the external sensors/stuff.
Use internal i2c bus for internal stuff, but use non-blocking library.

P) Cosmetics serial string formatting

Q) multiply current by two, I won't have time to calibrate and do all that stuff. *2 is good enough.




