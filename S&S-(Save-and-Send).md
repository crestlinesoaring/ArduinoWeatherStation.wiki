S&S is the method/routine to save weather and other data onto memory each minute, and send the accumulated data after a while to CSS.   

The goal is to save weather and enviromental data each minute up to at least a whole day.       
M's available storage is not enough to save as much.      
After consideration of FRAM, Flash, NV Sram and EEPROM, an EEPROM was chosen to save the data.      
The voltage (5V) and case (SO-8) used here allows us to use EEPROMs up to 2Mbits.      
A 2MBit (262144 Bytes) EEPROM is installed onto the ZS-042 DS3231 RTC.      
The raw data is 50 Bytes (check!)
old: Though this allows only for 17 hours of data, we can disregard the after-sunset to 1 am data.
old: Or add a second 2Mbit EEPROM on top of the existing.
These EEPROMS are Byte-wise and arranged in 1024 "pages", each "page" contains 256 Bytes. 
The arrangement can be considered as an array/table of 1024 lines with 256 bytes each line.     
Whenever any Byte in a "page" is changed, that whole "page" (i.e. all 256 bytes) is erased and rewritten.      
To simplify the addressing and to reduce wear&tear, we address and use the EEPROM by these "page" chunks.      
As of Jan 2018 our print-strings are around 110 Bytes.   
With raw data saved (calling the same string conversion and string building routines currently used), each "page" can hold 5 "minutes" of uncompressed raw data (50 Bytes each) and 6 Bytes used as flags.     
A more efficient saving scheme may be employed for even longer saving, Lance came up with a very efficient saving mechanism, reducing the crutial data to just a few bytes.
       
The addressing scheme to use the EEPROM is simple and straightforward:      
The time from 00:00 to 23:59 equals minute 0 to 1440.   
5 minutes of linear data are stored in each 256 Bytes "page".  
1440 minutes divided by 5 minutes = 288 "pages".  
   
Each minute the program runs, we use RTC's minute count at that time to form that minute's direct EEPROM address and location in the selected "page".      

Arduino wire library limits batches to 30 Bytes or so. Use EEPROM library from Christensen.      
For now, this flag just indicates if the 127 Bytes data of that page were sent (00) or not (FF).      

Since the Weather charts reset at midnight each day, we would only need to record data from midnight on.
Data from sunset on can be disregarded.

