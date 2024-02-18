Thingino is an external tree of the [Buildroot][1] tool. So the best possible documentation is available [here][2].

Thingino uses a slightly [modified version][3] of Buildroot, allowing to create better symlinks for truely relocatable toolchain.

Thingino uses its own `Makefile` to do most of the pre-build configuration. It then passes the build command to Buildroot.

Buildroot's native `make' directives are accessible from firmware using the `br-' prefix, e.g. `make br-help' will show help output from the Buildroot Makefile, while `make help' will only show help from the Thingino Makefile.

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

Thingino adds a few shortcut directives of its own:

- `bootstrap`                            - Install prerequisites
- `clean`                                - Remove `target` directory and `.config` file for the given board
- `distclean`                            - Remove all building files for the given board
- `rebuild-[pkgname]`                    - Combine `dirclean` and `rebuild`
- `pack`                                 - Download a corresponding bootloader and create a final firmware file
- `pad`                                  - Pad the final firmware file with zeroes to 16MB

[1]: https://buildroot.org/
[2]: https://buildroot.org/docs.html
[3]: https://github.com/buildroot/buildroot/compare/master...themactep:buildroot:master
