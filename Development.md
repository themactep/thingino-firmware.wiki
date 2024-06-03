## Buildroot

Thingino is an external tree of the [Buildroot][1] tool. So the best possible documentation is available [here][2].

Thingino uses a slightly [modified version][3] of Buildroot, allowing to create better symlinks for truly relocatable toolchain.

Thingino uses its own `Makefile` to do most of the pre-build configuration. It then passes the build command to Buildroot.

Buildroot's native `make` directives are accessible from firmware using the `br-` prefix, e.g. `make br-help` will show help output from the Buildroot Makefile, while `make help` will only show help from the Thingino Makefile.

### Bulding a Package 

Prefixed Buildroot `make` directives to work with a package at different stages:

- `br-[pkgname]`                         - Build and install [pkgname] and all its dependencies
- `br-[pkgname]-source`                  - Only download the source files for [pkgname]
- `br-[pkgname]-extract`                 - Extract [pkgname] sources
- `br-[pkgname]-patch`                   - Apply patches to [pkgname]
- `br-[pkgname]-depends`                 - Build [pkgname]'s dependencies
- `br-[pkgname]-configure`               - Build [pkgname] up to the configure step
- `br-[pkgname]-build`                   - Build [pkgname] up to the build step
- `br-[pkgname]-dirclean`                - Remove [pkgname] build directory
- `br-[pkgname]-reconfigure`             - Restart the build from the configure step
- `br-[pkgname]-rebuild`                 - Restart the build from the build step
- `br-[pkgname]-reinstall`               - Restart the build from the install step
- `br-[pkgname]-show-info`               - Generate info about [pkgname], as a JSON blurb
- `br-[pkgname]-show-depends`            - List packages on which [pkgname] depends
- `br-[pkgname]-show-rdepends`           - List packages which have [pkgname] as a dependency
- `br-[pkgname]-show-recursive-depends`  - Recursively list packages on which [pkgname] depends
- `br-[pkgname]-show-recursive-rdepends` - Recursively list packages which have [pkgname] as a dependency
- `br-[pkgname]-graph-depends`           - Generate a graph of [pkgname]'s dependencies
- `br-[pkgname]-graph-rdepends`          - Generate a graph of [pkgname]'s reverse dependencies
- `br-menuconfig`                        - Run Buildroot menuconfig
- `br-savedefconfig`                     - Save board defconfig
- `br-busybox-menuconfig`                - Run BusyBox menuconfig
- `br-linux-menuconfig`                  - Run Linux kernel menuconfig
- `br-linux-savedefconfig`               - Run Linux kernel savedefconfig
- `br-linux-update-defconfig`            - Save the Linux configuration to the path specified by BR2_LINUX_KERNEL_CUSTOM_CONFIG_FILE
- `br-list-defconfigs`                   - List all defconfigs (pre-configured minimal systems)
- `br-source`                            - Download all sources needed for offline-build
- `br-external-deps`                     - List external packages used
- `br-legal-info`                        - Generate info about license compliance
- `br-show-info`                         - Generate info about packages, as a JSON blurb
- `br-pkg-stats`                         - Generate info about packages as JSON and HTML
- `br-printvars`                         - Dump internal variables selected with VARS=...
- `br-make V=0|1`                        - 0 => quiet build (default), 1 => verbose build

Thingino adds a few shortcut directives of its own:

- `bootstrap`                            - Install prerequisites
- `clean`                                - Remove `target` directory and `.config` file for the given board
- `distclean`                            - Remove all building files for the given board
- `rebuild-[pkgname]`                    - Combine `dirclean` and `rebuild`
- `pack_full`                            - Download a corresponding bootloader and create a full firmware file
- `pack_update`                          - Create a firmware update file without a bootloader
- `update_ota IP=192.168.1.10`           - Upload and install firmware update, leave bootloader and most settings
- `upgrade_ota IP=192.168.1.10`          - Upload and install full firmware including bootloader

---

## Toolchains

### Available Toolchains for XBurst Development

These toolchains are designed to support various Ingenic SoC targets and leverage different versions of GCC (GNU Compiler Collection) and libc implementations (GNU and musl).

#### Toolchain Overview

The following toolchains are available for development:

- **GNU GCC Toolchains for XBurst1:**
  - `toolchain_xburst1_gnu_gcc12`
  - `toolchain_xburst1_gnu_gcc13`
- **Musl GCC Toolchains for XBurst1:**
  - `toolchain_xburst1_musl_gcc12`
  - `toolchain_xburst1_musl_gcc13`
- **Musl GCC Toolchains for XBurst2:**
  - `toolchain_xburst2_musl_gcc12`
  - `toolchain_xburst2_musl_gcc13`

#### Target SoCs

- **XBurst1 Targets:**
  - T10/T20/T21/T23/T30/T31 SoCs
- **XBurst2 Targets:**
  - A1/T40/T41 SoCs

#### GCC Versions

The toolchains are based on two versions of the GCC compiler:

- GCC 12
- GCC 13

These versions ensure compatibility with a wide range of software, offering developers the flexibility to choose a toolchain that best suits their project's requirements.

#### Choosing a Toolchain

When selecting a toolchain for your project, consider the following:

- **Target Architecture:** Ensure the toolchain supports your SoC (XBurst1 vs. XBurst2).
- **Libc Implementation:** Decide between GNU libc and musl libc based on your project's needs. Musl libc is designed for static linking and simplicity, while GNU libc offers extensive features and dynamic linking support.  
- `Musl is the default recommended toolchain for Thingino development.`
- **GCC Version:** Newer versions of GCC may offer better optimizations and more features. However, compatibility with your codebase should be verified.

#### Getting Started

Up to date Toolchains releases are always available on the [releases](https://github.com/themactep/thingino-firmware/releases/tag/toolchain) page.  Toolchains are updated weekly.

---

## Linux Containers

Are you interested in building or developing with Thingino but concerned about cluttering your system with additional software or needing to upgrade your operating system? Containers provide a streamlined and efficient solution, keeping your main system clean and uncluttered. Here's how you can leverage different types of container technologies to suit your development needs:

### Docker for Firmware Building
**Docker** is ideal for regular users who aim to build the firmware without permanent changes to their system configuration. It provides a lightweight, simple-to-manage virtual environment that replicates a fully operational Debian system. This setup minimizes setup time and gets you up and running quickly with the exact software dependencies required for compiling the firmware.

### LXC for Comprehensive Development
For developers requiring a more extensive and flexible development environment, **LXC (Linux Containers)** is recommended. LXC allows for a closer-to-metal operation than Docker, giving you more control over the environment and behaving more like a traditional VM. This is suitable for developers who need a full-blown Debian system that mimics a complete install, providing an environment that can handle not only firmware compilation but also detailed testing and debugging.

Both options ensure that your development activities are isolated from your primary system, reducing risk and simplifying both setup and cleanup processes. Start your containerized development journey today to combine the efficiency of your development workflow with the integrity of your operating system.

### Docker
-----------------------------------------------------------

Docker image for developing [Thingino firmware][4]
in a standardized and reproducible environment across different machines.

```
git clone https://github.com/themactep/docker-worker.git ~/docker-worker
cd ~/docker-worker
./run.sh thingino
```

### LXC
-----------------------------------------------------------

LXC serves as a lightweight alternative to Docker and is quite straightforward to use, especially if you're accustomed to Debian-based systems.

#### Getting Started with LXC

**Set Up Your Development Environment:**  
We've made installation easy with a prepared setup script, which automates the creation and configuration of a new container specifically for Thingino development. This script will prompt you to install LXC (if not installed), the platform we'll use to create and manage our isolated development environments.  Once LXC is installed, you can prepare your Thingino development environment. 

Download and execute the setup script by entering these commands in your terminal (ensure you're in the directory where you wish to download the script):

```bash
git clone https://github.com/gtxaspec/thingino-lxc && cd thingino-lxc
sudo bash setup_thingino_lxc.sh
```

Full source code to the installer is available here: [thingino-lxc](https://github.com/gtxaspec/thingino-lxc)

This script will automatically generate an LXC container named 'thingino-development' and install all the necessary tools and software required for Thingino development, including various thingino related repositories.

The script will automatically attach to the container after installation, dropping you to the command prompt.  You are now ready to start developing!

#### Accessing Your Development Environment

Whenever you're ready to start working, accessing your dedicated Thingino environment is simple:

**1. Open Your Terminal:**  
Launch your terminal to begin.

**2. Attach to Your Container:**  
Enter the following command to access your development environment:

```bash
attach-thingino
```

By running this command, you'll be placed directly into your Thingino development workspace inside the container, where you can code, build, and test within an isolated and dedicated environment.

**Exiting the Container**

To finish your session and return to your host system's command line, type `exit` and press Enter. This command logs you out from the 'dev' user. If you're still inside the container, typing `exit` again will disconnect you from it.

Remember, your LXC container retains its state between sessions, allowing you to pick up right where you left off by reattaching using the same command.

Installation Demonstration Video:

https://github.com/themactep/thingino-firmware/assets/12115272/f50f91c6-338b-4eaf-ac51-0a7e3248fb3b

---

### Benefits of Using Containers for Development

- **Isolation:** Keeps your primary operating system clean and unaffected.
- **Reproducible:** Simplifies the process of replicating or deleting the development environment.
- **Efficiency:** Containers typically use resources more sparingly than full virtual machines.

Now, you're all set to enjoy hassle-free development with Thingino in a clean, organized environment!


[1]: https://buildroot.org/
[2]: https://buildroot.org/docs.html
[3]: https://github.com/buildroot/buildroot/compare/master...themactep:buildroot:master
[4]: https://github.com/themactep/thingino-firmware
