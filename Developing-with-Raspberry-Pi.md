# Installation (Raspberry Pi)

Raspberry Pi is entirely suitable platform to develop this site. This page outlines how to set one up.

TIERS Equipement to borrow for Tuisku
  - Raspberry Pi 3 B+
  - SanDisk Ultra 16GB A1 class uSD
  - 220V PSU / 5 V, 3A wallwart
  - USB Type-A to microUSB power cable 40 cm
  - RJ45 Ether cable 1m

## System Creation

  - 2019-09-26-raspbian-buster-lite.img (use PATE Monitor's pminstall: writesd.py for convenience)
  - `apt update && apt upgrade`
  - `apt install git nginx python3-pip python3-dev build-essential libssl-dev libffi-dev python3-setuptools`
  - **change to local user `pi`**
  - Generate SSH keys `ssh-keygen -t rsa -b 4096 -C "your_email@utu.fi"
  - Add workstation (Windows) public SSH key to `~/.ssh/authorized_keys`
  - Configure Git `git config --global user.name "NAME NAME"` and `git config --global user.email "email@utu.fi"`
  - Add public key from Raspberry Pi to your Github account.
  - Read "Flask Server" (TBA) installation guide and follow the steps therein.


Tools for workstation
  - Visual Studio Code with Remote - SSH extension
  - WinSCP (VSC drag'n-drop works only towards remote!)

## Useful Resources

* [Icons Reference](https://www.w3schools.com/icons/icons_reference.asp) @W3School
* [CSS Selector Tutorial](https://vegibit.com/css-selectors-tutorial/) @Vegibit
