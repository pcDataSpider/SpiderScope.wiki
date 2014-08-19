# Control Messages

the following table lists different control message types and their parameters.

|Message type | Description | Message ID(hex) | Param 0 | Param 1 |Param 2|Param 3|
|---|---|---|---|---|---|---|
|Talk|gives host permission to communicate in single-duplex communication (not yet implemented)|0x00|||||
|Over|relinquishes host's permission to communicate in single-duplex communication (not yet implemented)|0x01|||||
|Bad|indicates an error in a packet|0x02|checksum of last good control packet|message ID of last good packet|||
|Version|request and send version numbers|0x03|version number||||
|Start|starts the desired channel|0x04|bitmask of channels to start||||
|Stop|stops the desired channels|0x05|bitmask of channels to stop||||
|Set|sets the channel’s state1.|0x06|channel #|new value|||
|Direction|states the current digital pin directions|0x07|bitmask of pins. 1=out 0=in||||
|Query|Requests channel state information|0x08|bitmask of channels to report||||
|Info|information about a channel[2]|0x09|channel #|current value|start/stop/direction states||
|Digital|information on a change in digital inputs|0x0A|pinout of digital inputs|timestamp of change|||
|Wave|set wave generator|0x0B|wave type[3]|period|duty/amp|Pin or PWM #||
|Point|sends a single point of ADC data|0x0C|Value and channel #. (channel # takes highest 4 bits)|Timestamp|||





(1) different channels will treat this differently. Analog inputs will treat this as the sample rate, in clocks-per-sample, NOT samples-per-second. Analog outputs treat this as a new PWM duty value from 0-1000. the Digital channel treat this as a bitmask for digital output pins. 

(2) different channels will treat this differently. Analog inputs will set the first parameter to the sample rate in ticks-per-sample, NOT samples-per-second. Analog outputs will set the first parameter to the current PWM duty value from 0-1000. both the analog input and analog output channels will set the second paramter to 0 if the channel is stopped, or 1 if the channel is active. the digital channel will set the first parameter to a bitmask of the digital pins, in and out, and the second parameter as a bitmask for the direction of all the digital pins. 0 for input, 1 for output. 

(3) Wave types include sine, and saw. (saw tooth NYI) 0 for sine, 1 for saw. 
