PCI device drivers should use ICM to communicate with the PCI bus driver. To accomplish that the parent fields in the driver info structure must be set. For PCI drivers the values should be:
* `parent_name = "PCI"`
* `parent_version_major = 1`
* `parent_version_minor = 0`

At the first time `init` is called the PCI bus drivers box and pid can be found using the `squire_ddm_driver_request_parent` function. The PCI bus driver provided by squire also provides a public header drivers/pci.h containing basic functions which encapsulates the ICM rpc functions (in one of the files including this header `DRIVER_IMPLEMENTATION` must be defined to actually implement the functions themselves):
* `pci_register_driver(char * device, squire_ddm_driver_t * pci_driver);` : This will inform the PCI bus driver that a driver will use PCI functions. The device parameter should contain the device name on which the driver will perform pci functions
* `pci_get_config(char * device, squire_ddm_driver_t * pci_driver, pci_config_t * pci_config);` : This will read the PCI config space of device `device` into `pci_config`
* `pci_get_regions(char * device, squire_ddm_driver_t * pci_driver, pci_regions_t * pci_regions);` : This will read the BAR information (and BAR sizes) of device `device` and store them in `pci_regions`