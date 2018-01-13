S&S is the method/routine to save weather and other data onto memory each minute, and send the accumulated data after a while to CSS.   

The goal is to save weather and enviromental data each minute up to at least a whole day.       
M's available storage is not enough to save as much.      
After consideration of FRAM, Flash, NV Sram and EEPROM, an EEPROM was chosen to save the data.      
The voltage (5V) and case (SO-8) used here allows us to use EEPROMs up to 2Mbits.      
A 2MBit (262144 Bytes) EEPROM is installed onto the ZS-042 DS3231 RTC.      
The raw data is 50 Bytes (check!)  
Ee can disregard data from after-sunset to midnight, as the next day starts with 00:00.  
These EEPROMS are Byte-wise and arranged in 1024 "rows/lines", each "row" contains 256 Bytes. 
The arrangement can be considered as an array/table of 1024 lines with 256 bytes each line.     
Whenever any Byte in a "row" is changed, that whole "row" (i.e. all 256 bytes) is erased and rewritten.      
   
To simplify the addressing (and to reduce wear&tear), we address and use the EEPROM by these "row" chunks.      
As of Jan 2018 our raw data per minute is 50 Bytes.   
So each "row" can hold 5 minutes of uncompressed raw data (5 x 50 Bytes each plus one byte each as a flag= 5 x 51 = 255 Bytes).      
       
The addressing scheme to use the EEPROM is simple and straightforward:      
The time from 00:00 to 23:59 equals minute 0 to 1440.   
As mentioned 5 minutes of linear data are stored in each "line".  
1440 minutes divided by 5 minutes = 288 "lines".  
   
Every minute the program runs, we strictly use RTC's minute count at that time to form that minute's direct EEPROM address and location in the according "line".      
Once the address is formed, the data of that minutes is stored.   
At the end of those 50bytes minute dat a flag is set.
For now that flag only denotes if the data has been transmitted to CSS or not.  

(Note: Arduino wire library limits transfers to 30 Bytes or so. Use EEPROM library from Christensen.)      

For now, this flag just indicates if the prior data was sent (00) or not (FF).      

Since the Weather charts reset at midnight each day, we would only need to record data from midnight on.
Data from sunset on can be disregarded.

