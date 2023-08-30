## Introduction
While we want to have an ultrasonic sensor eventually, currently we have a mechanical wind direction sensor that uses a rotating magnet to close one or two reed switches at a time.

## Circuit
The circuit is eight radial reed switch-resistor spokes with the center and outer edge of the circle tied together.  This forms a variable resistor whose resistance varies with which switches are closed.  This resistance is measured as an analog voltage in a voltage divider.

![Mechanical wind direction circuit](https://raw.githubusercontent.com/wiki/crestlinesoaring/ArduinoWeatherStation/MechanicalWindDirectionCircuit.png)

Only one reed switch, or two adjacent reed switches, will be closed at a time.  This means there are 16 measurable directions.  The resistances on the sensor may be found in [the PDF describing the part](https://github.com/crestlinesoaring/ArduinoWeatherStation/wiki/Argent80422WeatherSensor.pdf).  Using a derivation like [this](https://github.com/crestlinesoaring/ArduinoWeatherStation/wiki/MechanicalWindDirectionCutoff.xlsx), the ADC thresholds for choosing wind direction look like this:

![Wind direction ADC thresholds](https://github.com/crestlinesoaring/ArduinoWeatherStation/wiki/MechanicalWindDirectionThresholds.png)

Amazon: [Ambient Weather Wind Vane Replacement, WS-1080, WS-1090, WS-2080 Weather Stations](https://www.amazon.com/dp/B0141H7SW0)    



### Wind speed sensor   

## Introduction   
While we want to have an ultrasonic sensor eventually, currently we have a mechanical wind speed sensor that uses a rotating magnet (on the propeller) to activate a reed switch.   

## Circuit   
Just a pull up to load the reed switch, plus some RC filtering connected to an interrupt pin from the Arduino Mega    

Amazon: [Ambient Weather Wind Cups Replacement, WS-1080, WS-1090, WS-2080 Wireless Weather Station](https://www.amazon.com/dp/B0141GXCXK)    
