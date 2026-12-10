# Halcyon wiki

Halcyon is a Wayland shell built with Quickshell and QML for the Hyprland compositor. It
provides a bar, desktop panels, settings and a lock screen, while using independent system
services for networking, audio, power and authentication. It is not a full desktop
environment and does not provide everyday applications such as a browser or editor.

## Start here

1. [Installation](Installation.md) explains prerequisites, installer choices, upgrades and recovery.
2. [Using the desktop](Using-the-desktop.md) covers the bar, launcher, panels and shortcuts.
3. [Settings and customization](Settings-and-customization.md) explains how to change the desktop and where settings are stored.
4. [System integration](System-integration.md) covers services, screen sharing, authentication and power.
5. [Troubleshooting](Troubleshooting.md) provides diagnostic steps and known limitations.
6. [Architecture and development](Architecture-and-development.md) maps the source, startup sequence and checks.

The documentation describes the repository's bundled configuration. If you have kept or
changed your own Hyprland configuration, bindings and startup behavior can differ. Paths
shown as `~/.config` assume `XDG_CONFIG_HOME` is not set; the installer and settings storage
use that variable when it is set. Some applications and example bindings may still use
literal `~/.config` paths.

This is a **local working copy**, not the GitHub Wiki. It is excluded from normal Git
staging in this clone, so it will not be published with the README. Git's ignore mechanism
is not an access control: forced staging can still add these files.
