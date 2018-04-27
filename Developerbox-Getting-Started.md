[![Developerbox (cased)](http://people.linaro.org/~daniel.thompson/sn_pr20170922_01_photo1.jpg#1)](https://www.socionext.com/cn/pr/sn_pr20170922_01e.pdf)
[![Developerbox (board only)](http://people.linaro.org/~daniel.thompson/sn_pr20170922_01_photo3.jpg#1)](http://www.socionext.com/jp/pr/sn_pr20170922_01_photo3.jpg)

# Table of contents

   * [Platform firmware](#platform-firmware)
   * [Hardware setup](#hardware-setup)
      * [Minimal build](#minimal-build)
      * [DIMM slot layout](#dimm-slot-layout)
      * [UART for main system and CM3 SCP](#uart-for-main-system-and-cm3-scp)
      * [Workarounds for pre-production boards](#workarounds-for-pre-production-boards)
   * [DIP switches](#dip-switches)
   * [Hints and tips](#hints-and-tips)
   * [Troubleshooting](#troubleshooting)
   * [Reporting problems](#reporting-problems)

<!--
Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

To update (from vim) try  :.!../github-markdown-toc/gh-md-toc %
-->

# Platform firmware

The Developerbox firmware documentation has moved. Please see:

* [Getting Started](https://www.96boards.org/documentation/enterprise/developerbox/getting-started/)
* [Installation](https://www.96boards.org/documentation/enterprise/developerbox/installation/)
* [Build from source](https://www.96boards.org/documentation/enterprise/developerbox/build/)
* [Board recovery](https://www.96boards.org/documentation/enterprise/developerbox/installation/board-recovery.md.html)

# Hardware setup

This information has been superseded by the assembly guide, see: http://www.socionext.com/en/download/catalog/MN04-00002-1E.pdf

## UART for main system and CM3 SCP

The main system UART (used for OS console) is available via a micro-USB connector. On pre-production boards this connector is located on the back edge next to the front panenl pin header.

The CM3 SCP UART (used for low-level firmware upgrade) is availabled on the 96Boards low-speed connector: pins 1 (GND), 5 (TX) nd 7 (RX). Unfortunately on pre-production motherboards access is difficult because the LS connector has the wrong gender. Possible workarounds include:

1. Use a 2x22 2mm female-to-female ribbon cable as a converter. There are two caveats here: 1) for most cables the sides of the socket on the motherboard must be physically snapped off to provide clearance to attach the cable and, 2) most ribbon cable have connectors on same side of the ribbon meaning they swap odd/even rows making it *unsafe* to attach mezzanine boards to all 40 pins, however the 96Boards-uart mezzanine can still be used but it must be offset so that only one row of pins is connected to the ribbon cable. There are four possible ways to attach a mezzanine like this (and at least one will likely do physical damage) to review the [96Boards GPIO Pinout](https://www.96boards.org/pinout/) carefully.
2. Use 2mm female jumper cables to bring out just the UART signals from the LS connector.
3. De-solder the male connector and replace with male 2x20 2mm header.

## Workarounds for pre-production boards

The rear USB3 sockets have D+/D- swapped preventing the sockets from working. This can be workarounded around with custom cabling (either by modding a broken out USB cable or by switching the D+/D- lines of a hub with a wired "uplink").

The reset switch (and associated pin header) is connected to an advisory reset line rather than the power-on reset, making it unreliable. The power-on reset signal is available on pin 4 of the 96Boards low-speed connector. If you have a chassis reset switch it is recommended to use jumper wires to connect the switch across pin 2 (GND) and pin 4 (PWR_BTN_N) of the LS connector.

# DIP switches

As shipped the default DIP switch positions are:

 * DSW1: All off
 * DSW2: On (3, 4, 5, 6), Off (1, 2, 7, 8)
 * DSW3: All off

# Hints and tips

This section has moved, see [Getting started](https://www.96boards.org/documentation/enterprise/developerbox/getting-started/#hints-and-tips).

# Troubleshooting

## Screen freezes with ASUS GT710-SL-1GD5

To make GT710-SL-1GD5 run in PCIe Gen2 link speed and work stably, 
need to add configuration for nouveau driver.

In Debian Stretch:

    # echo "options nouveau config=NvClkMode=auto" >> /etc/modprobe.d/nouveau.conf
    # update-initramfs -u
    # reboot

# Reporting problems

Before reporting any problems with Developerbox please ensure that they
have not been reported already ([open
issues](https://bugs.linaro.org/buglist.cgi?bug_status=__open__&product=developerbox)) and 
that the problems described are specific to Developerbox.

Bugs can be reported at: [bugs.linaro.org](https://bugs.linaro.org/enter_bug.cgi?product=developerbox).