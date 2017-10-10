# Disclaimer

The Developerbox is not yet commercially available and users have been
allocated boards for testing purposes only. Please expect limited 
documentation and support until further notice.

# Reporting problems

This section applies only to participants in the Developerbox test programme.

Before reporting any problems with Developerbox please ensure that they
have not been reported already ([open
issues](https://bugs.linaro.org/buglist.cgi?bug_status=__open__&product=developerbox)) and 
that the problems described are specific to Developerbox.

Bugs can be reported at: [bugs.linaro.org](https://bugs.linaro.org/enter_bug.cgi?product=developerbox).

# Platform firmware

These instructions assume you have created a working directory and
stored its name in the environment variable, WORKSPACE.

## Cloning the sources

~~~ sh
git clone https://git.linaro.org/uefi/arm-trusted-firmware.git -b synquacer
git clone https://git.linaro.org/people/ard.biesheuvel/edk2.git -b x86emu
git clone https://git.linaro.org/people/ard.biesheuvel/edk2-platforms.git -b linarobox
git clone https://github.com/openssl/openssl  -b OpenSSL_1_1_0e
git clone https://github.com/ardbiesheuvel/X86EmulatorPkg
(cd CryptoPkg/Library/OpensslLib/; ln -s ../../../openssl .)
(cd edk2-platforms; ln -s ../X86EmulatorPkg .)
~~~

## Build ARM Trusted Firmware

~~~ sh
cd $WORKSPACE/arm-trusted-firmware
make \
	CROSS_COMPILE=aarch64-linux-gnu- \
	PLAT=ashbrook_5 \
	BL33_BASE=0x8200000 \
	all fiptool
tools/fip_create/fip_create \
	--dump \
	--tb-fw ./build/ashbrook_5/release/bl1.bin \
	--soc-fw ./build/ashbrook_5/release/bl2.bin \
	--scp-fw ./build/ashbrook_5/release/bl31.bin \
	./fip_all_arm_tf.bin
~~~

## Build EDK2

~~~ sh
cd $WORKSPACE/edk2
make -C BaseTools
. edksetup.sh

export PACKAGES_PATH=$WORKSPACE/edk2:$WORKSPACE/edk2-platforms
export ACTIVE_PLATFORM="`find $WORKSPACE -name LinaroBoard.dsc`"
export GCC5_AARCH64_PREFIX=$HOME/Apps/gcc-linaro-5.4.1-2017.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu-
unset ARCH

build -p $ACTIVE_PLATFORM -b DEBUG -a AARCH64 -t GCC5 -n `nproc`
~~~

## Updating the platform firmware

The platform firmware can be updated using a serial flasher accessed via
LS-UART0 or by using a JTAG programmer. Take great care using the serial
flasher. It is capable of (unbanked) self-update and, if used
incorrectly, can render the system unbootable and recoverable only by
using JTAG programmer.

To enable the serial flasher, turn the board off, set DSW2-7 to on, and
turn the board on again.

A "normal" firmware update includes the following:
~~~
flash write s-mir-cm3
# Send synquacer_eeprom_pcie0snoop_on_pcie1snoop_on.bin via XMODEM (minicom C-a s)
flash write arm-tf
# Send fip_all_arm_tf.bin
flash write uefi
# Send BL33_AP_UEFI.fd

# Clear the UEFI variable store
flash rawwrite 400000 30000
~~~

Very occasionally it may be required to update the CM3 firmware. Be aware that THIS COMMAND HAS THE CAPABILITY TO SOFT-BRICK YOUR BOARD. Use it only when completely necessary.

~~~
flash write s-REMOVEmasterCAPS-cm3
# Send new CM3 firmware via XMODEM
~~~

The following are legacy commands you may come across from time to time. Generally these are not required on recent software images.

~~~
flash write linux
flash write devtree
flash write initramfs
~~~

# Hardware setup

This section is primarily of interest to developers who received a bare motherboard rather than a pre-assembled PC tower case.

## Minimal build

The minimal build assumes you have a PC case; note that strictly speaking the case is optional since the reset and power buttons the case provides are replicated on the motherboard itself.

 * Install motherboard in PC case,
 * Connect USB3 front panel connector (F_USB1), 
 * Connect chassis power switch, power LED and HDD LED to pin header near RTC battery (J-PWR-SW, J-PWR-LED and SATA-LED; for LEDs the -ve pin is closest to the large ATX power connector,
 * Connect power supply to 24-pin ATX connector (ATX1).
 * Install RAM. Follow DIMM slot layout guide below.

Note on pre-production boards the reset switch may cause the board to hang so connecting it is not recommended. See workaround below.

## DIMM slot layout

The SynQuacer firmware will log boot information via LS-UART0 (115200
8N1, no flow control). If the DIMM slot layout is incorrect the 
following message will appear in the firmware log:

~~~
[SYSTEM] Starting read spd at sdram size
[SYSTEM] slot DIMM1: 4096MB UDIMM non-ECC
[SYSTEM] slot DIMM2: not detected
[SYSTEM] slot DIMM3: not detected
[SYSTEM] slot DIMM4: not detected
[ERROR] read spd at sdram non support dimm slot layout!
~~~

The following DIMM slot layouts may be used:

 * Single DIMM: DIMM2
 * Dual DIMM: DIMM2 and DIMM4
 * Quad DIMM: Use all slots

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