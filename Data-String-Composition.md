## This is the Composition of the MWX data string (WeatherString) values.   
It consists of time&date and weather data and other telemetric info.   
The WeatherString is assembled each minute.   
Values are comma separated.

This line is used for the examples below:   
15:45,1/6/2019,13.0,18,225,,,,,M,21s,,8.27,100,0221,13.6,-018,13.33,27:26,,1,-1732   


| Position | Function  |  Pattern  |  Unit  |  Example |
|----------------------------|------------------------------------------------|------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------|
1| time | "hour:minute"||15:45
2| date | "month/day/year"||1/6/2019
3| Wind speed | "12.3" | mph |13.0
4| wind speed | "12" | mph |max over 5 minute (gust)|18
5| wind direction | "360" | degrees|225
6| _outside temperature_ | _F_
7| _outside humidity_ | *"123"* | *%RH*
