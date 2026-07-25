The **[thingino Image Builder](https://image-builder.thingino.com/)** builds a thingino firmware image for your camera on demand. No toolchain, no Linux VM, no build environment, no account. Pick your camera, click Build, download the result.

Builds run on GitHub Actions from an exact, pinned commit, and the page shows you precisely which commit you got.

## Using it

1. Open [image-builder.thingino.com](https://image-builder.thingino.com/)
2. Pick your camera from the list (every thingino camera profile is there, including the experimental ones)
3. Optional: open **Settings** to switch the thingino branch (`master`, `ciao`, or `stable`). The camera list and the commit badge follow your choice
4. Click **Build** and watch the live status: queue position, progress, and a cancel button if you change your mind
5. When it finishes (usually 15 to 20 minutes), download your `.bin`. It stays available for 30 minutes
6. Flash it: put the camera in [[USB Boot Mode|USB-Boot-Mode]], then use the [Web Flasher](https://webflash.thingino.com/) or [thingino-dfu](https://github.com/wltechblog/thingino-dfu)

## Why use it instead of a release image?

**Most users should simply grab the prebuilt weekly images** from the [thingino-firmware releases](https://github.com/themactep/thingino-firmware/releases); that is also exactly what the [Web Flasher](https://webflash.thingino.com/)'s built-in release picker flashes for you. But when you want firmware that is up to date to the minute, the builder is the tool:

- **Freshest possible firmware**: it always builds the current tip of the branch you choose, including changes merged today
- **Every camera profile**: including experimental configs that are not part of the regular release images
- **Share links**: the **Copy link** button gives you a URL that opens the builder with your camera and branch already selected. Perfect for pointing someone to exactly the right image in support threads

The UI speaks 15 languages, auto-detected from your browser.

## Fair use

The service is free and shared by everyone, so a few limits apply: a couple of builds per hour per person and a global hourly cap with a queue. Identical requests are deduplicated, so if someone already built the exact same image a moment ago, you get it instantly instead of waiting for a rebuild.

## Building locally instead

If you want full control over the configuration, or you build often, see [[Building from sources|Building-from-sources]].

## Links

- Image builder: https://image-builder.thingino.com/
- Source code: https://github.com/thingino/thingino-image-builder
