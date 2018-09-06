This page will help you setting up your environment to execute code on the Hexagon DSP on a Dragonboard 410c.

# Setup
* Linux based host machine
* DragonBoard 410c running debian. You can get 96boards images [here](https://www.96boards.org/documentation/consumer/dragonboard/dragonboard410c/downloads/debian.md.html). The installation instructions are pretty straightforward and can be found [here](https://www.96boards.org/documentation/consumer/dragonboard/dragonboard410c/installation/)
* The Hexagon SDK
* A Linux kernel tree with support for the adsprpc driver

# Hexagon SDK
You need to install the Hexagon SDK in order to be able to compile the sample application. The SDK can be downloaded [here](https://developer.qualcomm.com/software/hexagon-dsp-sdk/tools). Choose version 3.2 as the latest 3.3 version has trouble to compile the sample applications.

# Linux Kernel
Let's say your working directory is ~/dev.

To compile the Linux kernel you'll need the [Linaro toolchain](https://releases.linaro.org/components/toolchain/binaries/latest/aarch64-linux-gnu/). Simply decompress the archive in ~/dev.

This kernel tree with FastRPC support is available [here](https://git.linaro.org/people/thierry.escande/kernel.git/log/?h=wip/fastrpc-db410c).

```
$ cd ~/dev
$ git clone -b wip/fastrpc-db410c https://git.linaro.org/people/thierry.escande/kernel.git
$ export ARCH=arm64
$ export CROSS_COMPILE=~/dev/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu-
$ cd kernel
$ make defconfig
$ make
```
Now you need to build a boot image for the db410c and boot it from fastboot. You'll need a few more tools to get such a boot image. These are dbtool and mkbootimg from the skales package
```
$ cd ~/dev
$ wget https://snapshots.linaro.org/96boards/dragonboard410c/linaro/debian/latest/initrd.img-4.14.0-qcomlt-arm64
$ git clone git://codeaurora.org/quic/kernel/skales

$ ~/dev/skales/dtbTool -o ~/images/dt.img -s 4096 ~/dev/kernel/arch/arm64/boot/dts/qcom/

$ export CMDLINE="root=/dev/mmcblk1p9 rw rootwait console=tty0 console=ttyMSM0,115200n8"
$ ~/dev/skales/mkbootimg --kernel ~/dev/kernel/arch/arm64/boot/Image \
               --ramdisk ~/dev/initrd.img-4.14.0-qcomlt-arm64 \
               --output ~/dev/boot.img \
               --dt ~dev/dt.img \
               --pagesize 4096 \
               --base 0x80000000 \
               --cmdline "${CMDLINE}";
```

You also need the apq8016 modem firmware files r1036.1 to get FastRPC support.
These files are about to released through the QDN. You'll need to replace the files
/lib/firmware/modem.* in your stock rootfs with the r1036.1 release.

On the DUT
3- build and install qrtr (Qualcomm IPC Router)
 git clone https://github.com/andersson/qrtr.git
 cd qrtr
 make
 sudo make install
 cd ..

4- build and install qmic (QMI IDL compiler)
 git clone https://github.com/andersson/qmic.git
 cd qmic
 make
 sudo make install
 cd ..

4- build and install rmtfs (Qualcomm Remote Filesystem Service)
 git clone https://github.com/andersson/rmtfs.git
 cd rmtfs
 make
 sudo make install

5- Build the libadsprpc.so library from imm/sources:
 git clone -b IMM.LE.1.0 https://source.codeaurora.org/quic/imm/imm/sources
 cd sources/adsrpc
 make
 sudo cp ./libadsprpc.so /usr/local/lib/
 sudo ldconfig

If needed, create the files that rmtfs provides to the modem:
 $ dd if=/dev/zero of=/boot/modem_fs1 bs=1572864 count=1
 $ dd if=/dev/zero of=/boot/modem_fs2 bs=1572864 count=1
 $ dd if=/dev/zero of=/boot/modem_fsc bs=1024 count=1
 $ dd if=/dev/zero of=/boot/modem_fsg bs=1572864 count=1

5- You can now configure the IPC router and Remote FS
qrtr-cfg 1
qrtr-ns
rmtfs &

Now check for the FastRPC support with:
 $ dmesg | grep fastrpc
You should get something like:
[   38.403583] qcom_smd_create_channel:  remoteproc0:smd-edge: new channel 'fastrpcsmd-apps-dsp' info-size: 40 fifo-size: 8192
[   38.403619] qcom_channel_scan_worker:  remoteproc0:smd-edge: new channel found: 'fastrpcsmd-apps-dsp'
[   38.404101] qcom_smd_create_device:  remoteproc0:smd-edge: registering 'fastrpcsmd-apps-dsp'
[   38.404790] qcom_smd_channel_set_state:  remoteproc0:smd-edge: set_state(fastrpcsmd-apps-dsp, 1)
[   38.404977] qcom_smd_channel_set_state:  remoteproc0:smd-edge: set_state(fastrpcsmd-apps-dsp, 2)

On the host:
Building matrix_multi sample app
Uncompress the attached archive and setup an SDK client command line environement:
 $ source PATH/TO/HEXAGON/SDK/setup_sdk_env.source

Build the binaries with the following commands:
 $ git clone https://git.linaro.org/people/thierry.escande/matrix_multi.git
 $ cd matrix_multi
 $ make tree V=UbuntuARM_Debug_aarch64
 $ make tree V=hexagon_Debug_dynamic

The resulting binaries will be in the following folders:
APPS: examples\common\matrix_multi\UbuntuARM_Debug_aarch64\ship
DSP: examples\common\matrix_multi\hexagon_Debug_dynamic\ship

Copy the content to the DUT
 $ scp matrix_multi/UbuntuARM_Debug_aarch64/ship/* root@DUT_IP_ADDR:~/apps
 $ scp matrix_multi/hexagon_Debug_dynamic/ship/* root@DUT_IP_ADDR:~/dsp

Once you've configured qrtr and launched rmtfs you should be able to run the matrix_multi demo.
On the DUT, set the library path to the apps and dsp folder you copied the sample before earlier:
 $ export ADSP_LIBRARY_PATH=~/dsp
 $ export LD_LIBRARY_PATH=~/apps

Now you're ready to run the example.
usage: ./matrix_multi <1/0 run locally> <uint32 size>

The matrix_multi example calculates the resulting matrix of multiplying two size x size matrices A and B, where A is a transposing matrix with a single 1 in each column and row and B has random values between 0..size-1.
