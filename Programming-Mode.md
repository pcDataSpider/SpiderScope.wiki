#Programming Mode

The programming mode on the DataSpider modules is used for [[updating firmware]] on the device. Due to how the Propeller chip operates, programming mode allows the host computer to reset the device remotely.

## Activating Programming Mode

To activate programming mode, turn the switch on the side of the device to "Prog". This switch should be located beside the USB connector. Make sure to deactivate programming mode after any updates are performed. The module may still appear to function even if it is in programming mode.

## Using the DapaSpider Module in Programming Mode

While in programming mode, the DataSpider module may still appear to function. As long as the host computer maintains an active connection, the module will continue functioning properly, however if the device is disconnected, or an active connection is disrupted due to closing the SpiderScope software, or an unexpected shutdown, the DataSpider module will reset if it is still in programming mode. Switch the device back into normal operating mode to avoid this.