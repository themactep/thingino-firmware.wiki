When it comes to installing a newer version of the firmware, there are several ways to do it. Some methods are easier than others, some are more appropriate for different situations. On this page we will try to cover all of them.

First of all, there are two approaches to updating the camera firmware. One is a partial update, where only the kernel, userland applications and the overlay partition are updated, leaving the bootloader and its environment settings intact. We call this *update*. The other is a full update, including the bootloader and the environment, leaving the camera in a pristine state, like after a hard factory reset. We call it *upgrade*.

### Upgrade and update from the development environment

In most cases, you will need to update or upgrade your firmware during development. To accommodate this need, we have added two commands to the thingino makefile: `make update_ota` and `make upgrade_ota`. Both need the IP address of the camera as the value of the `IP=` argument. Note that the camera should already be online to use this method.

The usual routine to build and install the new firmware would be as follows:

```
make
make pack
make update_ota IP=192.168.1.10
```

Although you can skip the `make pack` part, the firmware is automatically packed to meet the `update_ota` requirements.


### OTA upgrade from a running Linux shell

- `sysupgrade -p`
                                         - Update system minus uboot/env from github
- `sysupgrade -f`
                                         - Upgrade everything killing all your customization
- `sysupgrade /path/to/local/file.bin`
                                         - Install whatever you wish