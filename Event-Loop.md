# Event Loop

The DataSpider module has a dedicated cog for handling *events* for responding to, and activating various inputs and outputs. These events can be used to create extremely accurate pulses, clock signals, and the other logic that is very time sensitive. Each event has two parts, a condition, and one or more actions. When the condition of an event is true, the action(s) is executed on the device. Conditions include testing the state of digital inputs, and executing timing-dependant code via timers. Actions include setting the state of digital outputs, and activating analog inputs.

Events are set up on the device using the "event" message. See the message table for more information about the structure of the message. More than one action can be connected to a single condition. Some conditions and actions have a parameter that is used to specify which digital input/output is set, what timer is referenced, etc. Every event is represented by 4 or more numbers.

*Activate analog input 1, and set digital output 3 high when Digital input 0 goes high:*

condition | condition parameter | action | action parameter | action | action parameter | ...
---|---|---|---|---|---|---
OnHigh|0|AIStart|1|DOHigh|3
3|0|2|1|4|3||

##Timers
All timing is done via timers. There are a limited number of timers (32 as of 8/1/2014) that can be used. Each timer can be set for a certain period, counted in CPU cycles. Once a timer is given a period, events can then activate a timer. At the end of the timers period, actions can be setup to trigger at that time. An example of a brief pulse, activated by digital input 1:

    OnRising 1 : SetHigh DO0     'rising edge of pulse, activated by rising edge of DI1
    OnRising 1 : SetTimer 0      'set timer 0. when the countdown is finished, it will expire.
    OnExpire 0 : SetLow DO0      'falling edge of pulse, activated when timer 0 expires.

The pulse width would be determined by the period of timer 0, with longer periods leading to a longer pulse width.

The advantage of using the DataSpider to handle the events is the use of the device's CPU clock for timing. The Propeller chip has a 32 bit clock, running at around 80MHz, giving each clock tick around 12 nanoseconds. Most instructions on the chip consume around 4 clock cycles to execute, around 48 nano seconds. The speed of execution for events is directly proportional to the number of events to process. (timer conditional events take more time to execute than other events) The precision of the CPU clock is a great advantage for many time critical applications when responding to certain input triggers.

##Conditions

|Value|Condition|Parameter|Description|
|---|---|---|---|
|0|TimerExpire*|timer|execute when the specified timer expires|
|1|Always||execute on every loop iteration|
|2|OnChange|digital input to test|execute when specified digital input changes state|
|3|OnHigh|digital input to test|execute when specified digital input goes high|
|4|OnLow|digital input to test|execute when specified digital input goes low|
|5|WhileHigh|digital input to test|execute as long as specified digital input is high|
|6|WhileLow|digital input to test|execute as long as specified digital input is low|
|7|OnTrigger|trigger to use|execute when the specified trigger is activated|

*Only one TimerExpire condition should be used for each timer. If more than one events are tied to the same TimerExpire, only one event will be triggered. It is possible to link more than one action to a single condition instead.

##Actions

|Value|Action|Parameter|Description|
|---|---|---|---|
|0|SetTimer|timer|resets the specified timer. when its period is over, it will expire|
|1|DebugNotify|value|sends a debug message to the controlling device|
|2|AIStart|analog input|starts aquiring data from the specified analog input|
|3|AIStop|analog input|stops aquiring data from the specified analog input|
|4|DOHigh|digital input|sets the specified digital input high|
|5|DOLow|digital input|sets the specified digital input low|
