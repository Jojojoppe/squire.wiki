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

All needed content for the submessages are described in libsquire/include/squire_ddm.h. libsquire provides wrapper functions to ease the 
message passing:

    void squire_ddm_driver_register_device(char * device, char * type, squire_ddm_device_type_t device_type, char * parent);
    void squire_ddm_driver_request_parent(squire_ddm_driver_t * parent);
    void squire_ddm_driver_idm(char * type, unsigned int pid, unsigned int box, unsigned int function, void * data, size_t length, void * buffer, size_t bufferlength);
    void squire_ddm_driver_idmr(char * type, unsigned int pid, unsigned int box, unsigned int function, void * data, size_t length);

### Driver layout
A driver must define a `squire_ddm_driver_t` structure filled with important information and function pointers. This structure is sent to the DDM in a REGISTER_DRIVER message. To ease this libsquire provides a macro `SQUIRE_DDM_DRIVER(__driver_info_structure__)` to create the needed main function. The structure contains the following:

    typedef struct{
        char name[64];                                          // Name of driver
        uint16_t version_major, version_minor;                  // Version of driver
        char parent_name[64];                                   // Type of parent driver
        uint16_t parent_version_major, parent_version_minor;    // Minimal parent driver version (same major, minimal minor)
        unsigned int pid;                                       // PID of the driver, filled by SQUIRE_DDM_DRIVER macro
        unsigned int box;                                       // box for DDM-DRIVER communication
        unsigned int child_box;                                 // box for IDM communication, driver is the parent

        // Function callbacks
        void (*idm)(char * type, unsigned int function, void * data, size_t length, unsigned int from, unsigned int box);
        void (*enum)(char * device, char * type);               // Enumerate device(bus) for sub devices
        void (*init)(char * device, char * type);               // Bind driver to device and initialize device
        void (*deinit)(char * device);                          // Deinitialize device and unbind driver
        reserved;
        reserved;
        reserved;
        reserved;
        char supported[32][64];                                 // A list of 64 strings containing the supported type field
    } squire_ddm_driver_t;

## Driver and device initialisation
When the DDM finds a device which can be served by a driver, the driver received a `SQUIRE_DDM_SUBMESSAGE_INIT` message. This message contains the device name and the device type. When the `SQUIRE_DDM_DRIVER` macro is used the `init` function from the driver info structure is called. Note: This function is called every time the DDM finds a device which can be served by a driver, thus when initializing the driver itself (such as requesting the parent driver information) must keep track of that. Furthermore the driver itself must differentiate between different devices and device types.

The parent driver information is requested with the `SQUIRE_DDM_SUBMESSAGE_REQUEST_PARENT` message and is encapsulated in the `squire_ddm_driver_request_parent` function. 

### Using IO ports
In squire, only one program can use a certain IO port thus they must be registered at the squire kernel. This is done with the `SQUIRE_SYSCALL_IO_OPERATION_REGISTER_PORT` syscall or by using the libsquire function `squire_io_register_port`.

### Using physical memory
Physical memory can be mapped using the `SQUIRE_SYSCALL_MEMORY_OPERATION_MMAP_PHYS` syscall or by using the libsquire function `squire_memory_mmap_phys`.

### Using interrupts
Interrupts in squire are handled by the signal `SIGINTR` thus a driver must register the general interrupt signal handler with `signal`. Then the squire kernel must know which interrupt should cause a `SIGINTR`. This is done by using the `SQUIRE_SYSCALL_IO_OPERATION_REGISTER_ISR` syscall or the `squire_io_register_isr` function of libsquire. Note: PIC interrupts are placed by the x86 quire kernel at 0x20 and higher thus PIC0 is at 0x20, PIC1 at 0x21. To differentiate between different interrupt pins, squire provides the interrupt vector nuber in `extern unsigned int squire_extraval0`.