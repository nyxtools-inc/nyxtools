# NyxTools Base

<a name="install"></a>

## Install NyxTools Base

These steps use a **local Base package**. You need the `pi` command on your PATH, Python 3.13 or later, and Node.js 22.19 or later with built-in SQLite. Base members do not need separate installation. Check the selected member’s own prerequisites before using it.

1. Open a terminal in the trusted `nyxtools-pi` package directory containing `package.json`, `scripts/install.sh` and `bin/nyx-pi`. Keep this directory in place.
2. Run `./scripts/install.sh`. Read each prompt before accepting. Installing missing dependencies can use the network.
3. Run `./bin/nyx-pi doctor`. Resolve any reported installation error before continuing.
4. Start Pi with `./bin/nyx-pi`. At the Pi prompt, enter `/nyx-package-extension`. Check what loaded in the picker.
