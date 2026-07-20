## Updating Thingino Firmware

### How Often Should I Update?

Unlike most software, we don't recommend arbitrary upgrades. If your firmware is working great for you and you're not missing any of the new features, upgrading your firmware is generally unnecessary. Our nightly release system creates nightly builds, which contain new fixes and features but also new bugs. If you're contributing to the firmware as a developer, by all means we encourage you to follow our nightly builds, but for most folks this is unnecessary.

If you are experiencing problems, or if we've released a new feature you'd like to use, that's when it's time to update! Chances are high that whatever issue you've found has already been solved, and bug reports from old versions are likely to start with instructions to test on the current build. or, if you're a contributor who is helping to develop the firmware, staying current is important on the device you're developing with!

### Update vs. Upgrade

Note: We have supported a "partial" upgrade that leaves the bootloader and certain configuration options intact, however this has proven unreliable in practice and its use is discouraged outside of development use. The partial upgrades may be officially deprecated soon. 

First, it's important to understand the two approaches to updating the camera firmware:

1. **Partial Update (update):** This method updates only the kernel, userland applications, and the overlay partition, leaving the bootloader and its environment settings intact. 

2. **Full Update (upgrade):** This method includes the bootloader and environment, leaving the camera in a pristine state, similar to after a hard factory reset.

Full upgrade with provisioning is preferable as it leaves you with a clean fresh system. Provisioning is faster then hunting bugs from residual configs.

Partial upgrade preserves configuration which may conflict with the changes in the firmware. So if you have experience issues after a partial upgrade, perform a full upgrade and reconfigure the system.

### Upgrade From SD Card (where supported)

- Download the latest firmware image for your camera from https://thingino.com/
- Place the firmware file on a blank SD card
- Rename the file to `autoupdate-full.bin`
- Insert the card into the camera, and reboot

This would perform a **full upgrade**.

### Upgrade From the Camera Itself

When the camera is installed at its final location, the firmware can be upgraded to a newer version directly from within the camera's Linux system.
Log in via `ssh` and use the `sysupgrade` script to install a newer version of the firmware.

#### `sysupgrade`

To use the `sysupgrade` command, you can run it with one of the following options:

```sh
sysupgrade [-x] [-b] [-d <date>] [-f | -p | <file> | <URL>]
```

#### Options

- **`-f`**: Perform a full upgrade from GitHub. This upgrades the entire system, including the bootloader. It resets the U-Boot environment, which includes settings like your Wi-Fi SSID, password, and root password.
- **`-p`**: Perform a partial upgrade from GitHub. Upgrades the system while preserving the U-Boot environment. Note that `/overlay` is wiped during the upgrade — only settings stored in the U-Boot environment (`fw_printenv`) are preserved.
- **`-b`**: Upgrade only the bootloader.
- **`-d <date>`**: Install the release from the specified date (`YYYY-MM-DD`). If omitted, the latest available release is used.
- **`<filename>`**: Perform a full upgrade using a local file. Useful if you have already downloaded the firmware binary and want to upgrade without fetching it from a remote source.
- **`<URL>`**: Perform a full upgrade using a URL. This allows you to specify a direct URL to the firmware binary for the upgrade.
- **`-x`**: Skip the automatic self-update of the sysupgrade script before performing the system upgrade.
- **`-h`**: Display help information for the `sysupgrade` command.

#### Recommendations

A full upgrade (`-f`) is recommended for most users. It leaves the camera in a clean, pristine state and avoids issues caused by residual configurations conflicting with changes in the new firmware.

A partial upgrade (`-p`) can be used when you want to preserve your U-Boot environment settings (Wi-Fi credentials, root password, etc.), but be aware that `/overlay` is still wiped. If you experience issues after a partial upgrade, perform a full upgrade and reconfigure.

> [!IMPORTANT]
> After a full upgrade is complete, the system may take up to 60 seconds to complete provisioning and be ready for use.  Be patient.

#### How It Works

The `sysupgrade` script automatically downloads the latest precompiled build for your specific device from the Thingino GitHub repository. Whether you choose a full or partial upgrade, the script ensures that you are running the latest available firmware for your device.

By default, `sysupgrade` first checks for a newer version of itself on the `stable` branch and updates automatically. Use `-x` to skip this self-update.

If `/tmp` does not have enough free space to hold the firmware image, the script automatically falls back to downloading to the SD card (if one is mounted and writable).

#### Example Commands

1. **Full Upgrade (recommended):**
   ```sh
   sysupgrade -f
   ```
   This command will fetch the latest full upgrade from the GitHub repository and apply it, including the bootloader. The U-Boot environment will be reset.

2. **Partial Upgrade:**
   ```sh
   sysupgrade -p
   ```
   This command will fetch the latest partial upgrade from the GitHub repository and apply it, preserving your U-Boot environment. Note that `/overlay` is still wiped during the upgrade.

3. **Upgrade from a Local File:**
   ```sh
   sysupgrade /path/to/firmware.bin
   ```
   Replace `/path/to/firmware.bin` with the actual path to your firmware file. This command will perform a full upgrade using the specified file.

4. **Upgrade from a URL:**
   ```sh
   sysupgrade https://example.com/firmware.bin
   ```
   Replace `https://example.com/firmware.bin` with the actual URL of the firmware binary. This command will download the firmware from the URL and perform a full upgrade.

5. **Upgrade to a Specific Release Date:**
   ```sh
   sysupgrade -f -d 2026-07-15
   ```
   This command will install the firmware release from the specified date.

6. **Upgrade Bootloader Only:**
   ```sh
   sysupgrade -b
   ```

> [!IMPORTANT]
> If you are trying to upgrade thingino from a really old build, you might need to update the upgrading script first.
> Run the following command on the camera:
> ```sh
>curl -sL -o /sbin/sysupgrade https://raw.githubusercontent.com/themactep/thingino-firmware/refs/heads/stable/package/thingino-sysupgrade/files/sysupgrade && chmod +x /sbin/sysupgrade
>```
> then run `sysupgrade -f` as usual.

> [!IMPORTANT]
> If `sysupgrade` fails with a message about upgrade partitions, you need to enable updates first:
> ```sh
> fw_setenv enable_updates true
> ```
> Then **reboot the camera** and run `sysupgrade` again. This only needs to be done once.

### From the Web Interface

Head to the "Tools > Flash Operations" within the web interface.
The sysupgrade tool runs the `sysupgrade` command (see below) and posts the output of the command in the web page so you can see the progress of the upgrade.  

![image](https://github.com/user-attachments/assets/954c274c-492f-46ea-974a-8c136cc513c8)

### From the Development Environment

During development, you may need to update or upgrade your firmware frequently.
To make this process easier, two commands have been added to the Thingino makefile: `make update_ota` and `make upgrade_ota`.
Both commands require the IP address of the camera as the value of the `IP=` argument.
Note that the camera should be online to use this method.

The usual routine to build and install the new firmware would be as follows:

```sh
make update_ota IP=192.168.1.10
```

or

```sh
make upgrade_ota IP=192.168.1.10
```

### Switching between camera models

If you happen to flash a wrong version of Thingino, you can switch to another image from within the system.
Run `gestalt` and select a correct camera configuration from the list, then run `sysupgrade -f`.


### Troubleshooting

#### Not enough free space

Cameras like Xiaomi MJSXJ03HL with low-end SoC, large sensor resolution, and large flash memory (16MB) can have issues trying to install an update:

```
   \\   _______ _     _ _____ __   _  ______ _____ __   _  _____
   )\\     |    |_____|   |   | \  | |  ____   |   | \  | |     |
  (  /     |    |     | __|__ |  \_| |_____| __|__ |  \_| |_____|
  / /
        xiaomi_mjsxj03hl_t31n_jxq03p
        master+8b67c2e, 2024-10-02 00:02:24 -0400

root@ing-xiaomi-mjsxj03hl-8a0a ~# sysupgrade -p
Partial upgrade from GitHub
Upgrading from GitHub
Not enough free space to download firmware: 16449536 > 13631488
```

If the camera has an SD card inserted, `sysupgrade` will automatically attempt to use it for downloading when `/tmp` is too small. If no SD card is available, you can change the memory mapping to give the system more space:

```
fw_setenv osmem 52M@0x0; fw_setenv rmem 12M@0x3400000; reboot
```

Then do the upgrade and reset the memory mapping back if needed (not needed with full upgrades):

```
fw_setenv osmem 32M@0x0; fw_setenv rmem 32M@0x2000000; reboot
```

#### Flashed master branch and cannot revert to stable

If you have flashed master recently then you have a new U-Boot which no longer supports flashing via SD-card and other traditional methods. To get back to stable, first build the stable branch for your device.

Then locate `images/u-boot-lzo-with-spl.bin` and copy the stable branch version of this file to the camera: 

```
scp -O output/images/u-boot-lzo-with-spl.bin root@<IP>:/tmp/
```

Now, carefully, enter the command to flash U-Boot back to the stable version:
```
flashcp -v /tmp/u-boot-lzo-with-spl.bin /dev/mtd0
```

Reboot and you will be able to flash a stable build using the `autoupdate-full.bin` method via SDcard.
