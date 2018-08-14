We try to use as many off the shelf components, of which some need slight modifications.    
Below is a list of those soft and hardware mods.   

Software:   
Mega:   
The Mega bootloader needs to be changed to one which allows for remote updates.   
Bootloader updates are made via an ISP port. An USBasp with updated firmware (to allow >64K bootloaders) is plugged onto that ISP port for the bootloader update. The TCP settings need also to be stored in EEPROM.   
In future it would be great to program actual current software and the TCP settings right with the bootloader.   

USB AVR:   
The Mega has another AVR on board which takes care of the USB communications. Since the MWX is by itself, it only needs the USB when updates right at the MWX are performed. That chip consumes much power for a function which is very rarely used. 

Nico was kind enough to add a power down capability to his excellent   
NicoHood/HoodLoader2   
https://github.com/NicoHood/HoodLoader2   
so we can now power down that chip if it's not needed.    
That chip has it's own ISP port so updating it is as easy as the main Mega AVR.   