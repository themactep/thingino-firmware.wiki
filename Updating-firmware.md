### OTA upgrade from a running Linux shell

- `sysupgrade -p`
                                         - Update system minus uboot/env from github
- `sysupgrade -f`
                                         - Upgrade everything killing all your customization
- `sysupgrade /path/to/local/file.bin`
                                         - Install whatever you wish