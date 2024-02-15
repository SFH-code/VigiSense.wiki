# Communication design 
When the Raspberry Pi detects an abnormal value from the biosensors, it triggers a response event that runs as a means to ask for aide. This is explored in several ways. 

>1. Through the CAN bus interface to the apparatus that the worker is using.
>2. Through a Bluetooth broadcast system.

## CAN interface
Resources found: https://www.analog.com/en/resources/technical-articles/understanding-can-transceiver-how-validate-multinode-can-system-performance.html

It would need to be connected to the apparatus CAN bus interface and have the convention of displaying logic signals that uses the convention shown in a CAN node. 

## Bluetooth
Resources found: https://people.csail.mit.edu/albert/bluez-intro/c54.html

It would have a thread running Bluetooth scans, where if a response event is triggered it will broadcast a call for aide through Bluetooth. 

Note: These 2 systems are still being designed and can be considered naive, where testing might prove to make this system not feasible.