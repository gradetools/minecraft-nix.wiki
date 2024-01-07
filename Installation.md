# installation!

This part will guide you on the installation process.

## Prerequisites
You must have the following to be able to install the server setup to your system.

- NixOS
- Internet Connection
- Git

<img src="https://em-content.zobj.net/source/twitter/376/warning_26a0-fe0f.png" alt="warning" title="warning" align="right" height="60" />

WARNING!
======================
The `hardware-configuration.nix` file will **NOT** work on your system. You will have to delete the existing `hardware-configuration.nix`, and source your own in `flake.nix`. Because of modifications like these, we may not be able to assist you if you run into problems. After you do this change, you will have to build in impure mode, by running `--impure` when building.

## Installation
After you've installed NixOS to your computer, you can do the following:
1. Clone this repository
    - `git clone https://github.com/gradetools/minecraft-nix.git`
2. build it!
    - impure mode: `nixos-rebuild boot --flake .#grade-mc-server --impure`
    - not impure mode: `nixos-rebuild boot --flake .#grade-mc-server`
3. reboot
4. login as root
5. change password for user `leviticusc`
    - `passwd leviticusc`
6. login as `leviticusc`
7. clone again
    - your username gets changed when you build for the first time so please clone again.

## done!
the server starts on login, so theres nothing else you need to do there