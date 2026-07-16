### Introduction

Thingino is an open source firmware for IP cameras built on an Ingenic SoC.
This independent project has a vision and approach that embraces the open source ideals.  

Thingino does not try to build a universal firmware file that would be used on multiple camera models.
Instead, we build a firmware which is nicely tailored to the targeted hardware, with minimum overhead.

**At its core, Thingino is a builder. It takes building blocks from various sources, such as the bootloader, kernel, drivers, and userspace packages, and assembles them into a firmware image tailored specifically for your device.**

**This is what makes Thingino flexible: if a firmware profile does not exist for your camera yet, you can create one. Identify your hardware, connect the right blocks together, and Thingino builds the rest.**

Thingino is young but develops fast. You should expect frequent updates, exciting new features, and occasional breaking changes.

Thingino is transitioning from [prudynt][1] to [Raptor][2], its own fully open modular streaming system. Raptor will be the default streamer in an upcoming release, and prudynt is being deprecated.

For more details on our project philosophy, please see the [Project Philosophy](https://github.com/themactep/thingino-firmware/wiki/Project-Philosophy) page.

Please join our [Telegram channel][3] and [Discord server][4] for realtime conversation with developers and users of the firmware. 

New users can begin by visiting the [[Getting Started|getting-started]] entry.  

### About the Wiki

The Thingino Wiki is a comprehensive collection of in-depth, technical material designed to support both novices and experienced users alike. We strive to present information in a clear, simple, and accessible way to make it easy for you to understand and use.

While our wiki aims to be user-friendly, most sections involve technical details that could seem a bit complex. We acknowledge that certain aspects of the project might be challenging due to their technical nature.

Whether you're just starting out or diving into more advanced topics, you'll find helpful resources throughout the wiki. Our goal is to provide you with the information you need to confidently work with your Thingino device.

We're constantly improving our content and welcome your contributions to the wiki to help enhance the experience for everyone.

[1]: https://github.com/gtxaspec/prudynt-t
[2]: https://github.com/gtxaspec/raptor
[3]: https://t.me/thingino
[4]: https://discord.gg/gFc9jR2eXV