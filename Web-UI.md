Thingino Web UI is based on OpenIPC Web UI and is developed by its original author. While there are many similarities, there are also some significant differences.

### Firmware updates from Web UI

Custom builds do not follow the usual OpenIPC partitioning patterns. Each new build has its own partitioning, so new partitions cannot directly replace existing ones. The existing system must be upgraded as a whole.

### Majestic

Majestic is proprietary software with a closed code base. We try to minimize the use of Majestic in our custom builds. If some functionality can be achieved without Majestic, then the functionality provided by Majestic will not be used.

### Web Console

The web console is gone. If you have access to the web interface, you also have access to `ssh`. Please use it.