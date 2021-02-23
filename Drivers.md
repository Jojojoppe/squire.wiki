Drivers for squire are implemented in normal running programs. At startup they register themselves at the driver-device manager (DDM) and must respond to certain messages on some of its message queues. A driver should listen to three message queues:
* DDM message queue: This queue is used for communication with the DDM
* IDM message queue: This queue is used for inter-driver communication (i.e. when a PCI device driver must communicate with the PCI driver)
* UDM message queue: This queue is used for user-driver communication and should implement functions like `write` and `read`