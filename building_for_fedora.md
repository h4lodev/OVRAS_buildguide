* [Requirements](#requirements)
  * [Git](#git)
  * [Compiler and Build Essentials](#compiler-and-build-essentials)
  * [Qt](#qt)
  * [Package Manager](#package-manager)
  * [Official Qt Installer](#official-qt-installer)
  * [`qtchooser` and versions](#qtchooser-and-versions)
  * [X11](#x11)
  * [DBUS](#dbus)
  * [PulseAudio](#pulseaudio)
  * [SteamVR](#steamvr)
  * [clang-tidy and bear](#clang-tidy-and-bear)
* [TL;DR](#tldr)
  * [Fedora](#fedora-44)
* [Building](#building)
* [Configuring](#configuring)
* [Installing](#installing)
* [Contributing](#contributing)

Unless you have a good reason not to, just copy and paste the TL;DR section into your terminal.

# Requirements

## Git

You will need `git` to clone the repo.

```bash
sudo dnf -y install git
```

## Compiler and Build Essentials

You will need either `clang` version `>=5.0` or `gcc` version `>=7` due to C++17 support.
Fedora 44 ships a current `gcc` (well above the minimum) via the `Development Tools` group, along with OpenGL development headers.

```bash
sudo dnf -y group install development-tools c-development
sudo dnf -y install mesa-libGL-devel binutils-gold
```

Note: the project's build scripts link with `-fuse-ld=gold`, so the GNU gold linker is required specifically. having the regular `ld` from `binutils` is not enough. Fedora ships gold as the separate `binutils-gold` package.

## Qt

At least version `5.12` is required. Fedora 44's repositories currently carry Qt `5.15.x`, which satisfies this.

## Package Manager

Fedora's official repositories have up-to-date Qt5 packages, so you generally won't need the official Qt installer.

```bash
sudo dnf -y install qt5-qtbase-devel qt5-qtdeclarative-devel qt5-qtmultimedia-devel qt5-qtquickcontrols qt5-qtquickcontrols2 qt5-qtsvg-devel qt5-qttools-devel qt5-qtx11extras-devel qt5-qtwebsockets-devel
```

Note: on Fedora, the Qt5 `qmake` binary is typically installed as `qmake-qt5` rather than plain `qmake`, since Qt4's `qmake` may also be present. Use `qmake-qt5` in place of `qmake` throughout this guide unless you've set up `qtchooser` (see below) or symlinked it yourself.

## Official Qt Installer

If Fedora's packaged Qt version ever falls behind what you need, you can instead use the [official Qt installer](https://www.qt.io/download-qt-installer).

### `qtchooser`
After installing using the official installer you will likely need to run `qtchooser -install <name> <qmake-location>` in order for Qt to use the correct version. See the `qtchooser` section below.

## `qtchooser` and versions

If you have multiple Qt installations you might need to select the correct one using `qtchooser`. Fedora does not install `qtchooser` by default; install it if you need it:

```bash
sudo dnf -y install qt5-qtbase-devel
```

(`qtchooser` is bundled with `qt5-qtbase-devel` on Fedora.)

Type `qmake-qt5 --version` (or `qmake --version` if you've set up `qtchooser`) into the terminal to see which version you're currently using:
```bash
$ qmake-qt5 --version
QMake version 3.1
Using Qt version 5.15.x in /usr/lib64
```
If you get a version equal to or above `5.12` you're all good.

You can list currently installed versions with `qtchooser -l`:
```bash
$ qtchooser -l
5
qt5-x86_64-linux-gnu
qt5
```

If you installed via the official Qt installer instead of the Fedora packages, you'll need to install and select that version instead, following the same `qtchooser -install <name> <path-to-qmake>` and `export QT_SELECT=<name>` steps as described upstream.

## X11

X11 packages are currently needed for sending keystrokes to the desktop from VR.
Install the packages on Fedora with:

```bash
sudo dnf -y install libX11-devel libXt-devel libXtst-devel
```

This feature and dependency can be disabled during compilation.

## DBUS

DBUS is needed for controlling media players from VR.

```bash
sudo dnf -y install dbus-devel
```

This feature and dependency can be disabled during compilation.

## PulseAudio

PulseAudio is needed for controlling audio devices through the Audio tab.

```bash
sudo dnf -y install pulseaudio-libs-devel
```

This feature and dependency can be disabled during compilation.

## SteamVR

On a completely fresh Fedora install the program also requires the following libraries to run.

```bash
sudo dnf -y install SDL2-devel vulkan-loader-devel
```

## `clang-tidy` and `bear`

This is only relevant for building on CI servers.
Unless you're checking code quality you will not need this.

In order to use `clang-tidy` you will need `bear` and `clang-tools-extra` in addition to the above (and `clang`).
You will only need this if you're going to make contributions to the codebase.

```bash
sudo dnf -y install bear clang clang-tools-extra
```

# TL;DR

## Fedora

```bash
# Install git
sudo dnf -y install git
# Clone repo and change directory
git clone https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings --depth=1
cd OpenVR-AdvancedSettings
# Install build tools
sudo dnf -y group install development-tools c-development
sudo dnf -y install mesa-libGL-devel binutils-gold
# Install Qt
sudo dnf -y install qt5-qtbase-devel qt5-qtdeclarative-devel qt5-qtmultimedia-devel qt5-qtquickcontrols qt5-qtquickcontrols2 qt5-qtsvg-devel qt5-qttools-devel qt5-qtx11extras-devel qt5-qtwebsockets-devel
# Install additional features
sudo dnf -y install libX11-devel libXt-devel libXtst-devel dbus-devel pulseaudio-libs-devel
# Install necessary SteamVR libraries
sudo dnf -y install SDL2-devel vulkan-loader-devel
# Compile (Fedora's Qt5 qmake is named qmake-qt5)
qmake-qt5
make -j$(nproc)
```

# Building

You will need the requirements above.

If you want a default build, run `qmake-qt5; make` (substitute `qmake` if you've configured `qtchooser` to select Qt5 by default) in the project directory.
This is what most users will want.

Build artifacts can then be cleaned up with `make clean`.

# Configuring

Configuration changes must be made in the `qmake` step by passing arguments.
If you don't know why you would change any of these then you don't need to.

If you wanted to use `clang` instead of `gcc` you would type
```bash
qmake-qt5 -spec linux-clang
```

The following values can be appended to the `CONFIG` internal variable in order to enable or disable features.

| Value | Purpose |
| ----- | ------- |
| `noX11` | Disables X11 specific features (VR to keyboard input). |
| `noDBUS` | Disables DBUS specific features (control media players). |
| `noPulse` | Disables PulseAudio specific features (change audio devices). |
| `debugSymbolsAndLogs` | Enables debug symbols and debug logging calls (while still having release optimizations). |
| `warnings_as_errors` | Makes compiler warnings failing errors (not needed unless you're changing the source). |

The values are case sensitive.

If you wanted to disable X11 specific features you would type
```bash
qmake-qt5 CONFIG+=noX11
```

If you want to disable both X11 and DBUS features you would type
```bash
qmake-qt5 CONFIG+=noX11 CONFIG+=noDBUS
```

If you want to disable X11, DBUS and PulseAudio features you would type
```bash
qmake-qt5 CONFIG+=noX11 CONFIG+=noDBUS CONFIG+=noPulse
```

If you want to compile with warnings as errors you would type
```bash
qmake-qt5 CONFIG+=warnings_as_errors
```

The location for `make install` can be configured in the `qmake` step.
This is done by setting the `PREFIX` variable.
```bash
qmake-qt5 PREFIX=/my/path/
```
If no `PREFIX` variable is set a default value will be used.

# Installing

The application can be installed by running `sudo make install` in the directory of the `Makefile`.
This will copy the build directory to `/opt/OpenVR-AdvancedSettings/AdvancedSettings` by default.
The `PREFIX` location can be changed while running `qmake-qt5` by writing `qmake-qt5 PREFIX=/your/dir/here`, then `make` and `sudo make install`.

# Contributing

For full details, see [CONTRIBUTING.md](CONTRIBUTING.md) (this is from the OVRAS Github repo, this will not lead anywhere, sorry!)
