Drivers for squire are implemented in normal running programs. At startup they register themselves at the driver-device manager (DDM) and must respond to certain messages on some of its message queues. A driver should listen to three message queues:
* DDM message queue: This queue is used for communication with the DDM
* IDM message queue: This queue is used for inter-driver communication (i.e. when a PCI device driver must communicate with the PCI driver)
* UDM message queue: This queue is used for user-driver communication and should implement functions like `write` and `read`

The DDM is running on thread `SQUIRE_DDM_PID` and uses `SQUIRE_DDM_DRIVER_BOX` as message queue for the DDM-driver communication. The messages passed to the DDM (and from the DDM to the driver) and IDM messages must follow a strict layout. A DDM/IDM message can contain multiple submessages (when multiple functions must be executed in one call). All of the following operations and structure layouts are provided in squire_ddm.h of libsquire. The DDM/IDM message starts with a header:

    typedef struct{
        uint32_t messages;        // Number of submessages in DDM message
        uint32_t length;          // Length of DDM message (including this header)
    } squire_ddm_message_header_t;

And directly following the message header each submessage is placed. A submessage contains its own header following the format:

    typedef struct{
        uint32_t submessage_type; // A type, value found in squire_ddm_submessage_type_t
        uint32_t length;          // Length of the submessage (including this header)
    } squire_ddm_submessage_header_t;

The different submessage types are:
* `SQUIRE_DDM_SUBMESSAGE_REGISTER_DRIVER` : A DDM-DRIVER message from driver to DDM to register itself as driver
* `SQUIRE_DDM_SUBMESSAGE_INIT` : A DDM-DRIVER message from DDM to driver to initialize a device (and driver itself if needed)
* `SQUIRE_DDM_SUBMESSAGE_ENUM` : A DDM-DRIVER message from DDM to driver to enumerate a certain bus/device
* `SQUIRE_DDM_SUBMESSAGE_REGISTER_DEVICE` : A DDM-DRIVER message from driver to DDM to register a device
* `SQUIRE_DDM_SUBMESSAGE_REQUEST_PARENT` : A DDM-DRIVER message from driver to DDM to request driver information of a parent drive (such as the PCI bus driver for a PCI device driver)
* `SQUIRE_DDM_SUBMESSAGE_PARENT` : A DDM-DRIVER message from DDM to driver, response to the REQUEST_PARENT message
* `SQUIRE_DDM_SUBMESSAGE_IDM` : An IDM message from DRIVER to PARENT DRIVER
* `SQUIRE_DDM_SUBMESSAGE_IDMR` : An IDM message from PARENT DRIVER to DRIVER, the response to IDM