# NFS

Network File System (NFS) is natively integrated into Thingino, allowing you to mount remote network shares to your device.

## Basic Mounting
To mount an NFS share, use:
```bash
mount -t nfs -o nolock <server_ip>:<remote_path> <local_mount_point>
```

Example:
```bash
mount -t nfs -o nolock 192.168.1.1:/mnt/share /mnt/nfs
```

## Important Parameters
- `-t nfs`: Specifies NFS as the filesystem type
- `-o nolock`: Disables file locking, often necessary for embedded systems
- `<server_ip>`: The IP address of your NFS server
- `<remote_path>`: The exported directory on the NFS server
- `<local_mount_point>`: The directory on your Thingino device where the share will be mounted

## Prerequisites
- Ensure the mount point directory exists before mounting
- The NFS server must have the share properly exported. On a Linux server use `# exportfs -rav` after adding your shares to `/etc/exports`
- Network connectivity must be established between server and device
- Thingino supports nfs `v2` and `v3`, not v4
- Make the mount persistent by setting the NFS share path with:
```bash
jct /etc/thingino.json set nfs_share "<server_ip>:<remote_path>"
```
This is automatically mounted at `/mnt/nfs` on boot by the `S43mounts` init script.

# SMB (CIFS)

Thingino supports CIFS (SMB) but it is not enabled by default. To enable CIFS support, you can add the following build option to your configuration:

```bash
BR2_PACKAGE_THINGINO_KOPT_CIFS=y
```

This option will:
1. Enable the necessary kernel configurations for CIFS support.
2. Include CIFS utilities in your build.

For detailed instructions on modifying your build configuration, refer to the [Build Configuration](https://github.com/themactep/thingino-firmware/wiki/Buildroot#localfragment-and-localmk) section of the Thingino wiki.