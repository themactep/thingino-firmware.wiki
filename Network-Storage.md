# NFS Support in Thingino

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
- The NFS server must have the share properly exported
- Network connectivity must be established between server and device
