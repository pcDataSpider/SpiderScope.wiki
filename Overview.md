#Firmware Overview

The firmware is written in both SPIN and Propeller Assembly languages. Each .spin file can contain both SPIN code and assembly code in the same file. The Data Spider modules mostly use SPIN code, except in places that require as much performance as possible. This includes the raw USB communication code, the ADC data acquisition, PWM loops for analog outputs, and other time sensitive code. 

The Propeller has 8 Cogs (processing cores) that act independently, communicating with each other via shared main memory. The main file, [PropDAQ-PWM](../blob/master/PropDAQ-PWM.spin) initializes other Cogs and sets up the device on start up. The initial Cog shuts down after setup is complete. Each Cog has a separate function. More information about the Cogs and the Propeller chip can be found in the [Propeller Manual](http://www.parallax.com/downloads/propeller-manual)

####Read Loop Cog

This Cog is responsible for parsing the incoming rx communication buffer, handling incoming control packets, and formatting the ADC buffer in order to send it to the tx buffer for the communication cog to send to the host device.

####Data Loop Cog

In the latest testing branch, this Cog is responsible for formatting and sending ADC data to he tx buffer instead of the Read Loop Cog. 

####The ADC Cog

This Cog is responsible for working with the ADC chip and collecting data in a small circular buffer. This cog is responsible for accurate timing to maintain a given sample rate. The Data is later processed and sent to the host device in the supervisor cog. All analog inputs share the same ADC cog. High sample rates on one channel will affect the maximum sampling rate of other channels.

####The PWM Cogs (x2)

These Cogs are responsible for keeping the analog outputs at a certain level by using a PWM loop. The output is then filtered to create a true analog signal. Each analog output requires a separate cog due to timing issues.

####Wave Generator Cog

This Cog generates waveforms on the analog outputs. It interacts with the PWM cogs to generate the signal. Each waveform requires a separate Cog due to timing issues.

####Communication Cog

This Cog monitors the USB traffic and fills the rx buffer with data. It does not do any processing on the incoming data stream. It also sends any data waiting in the tx buffer

####Digital IO

This Cog monitors the digital IO channels for any changes. It notifies the supervisor Cog of any change on digital inputs, and responds to any requests to change digital outputs from other cogs.