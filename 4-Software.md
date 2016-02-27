# Software

How to prepare your BeagleBone Black to use as BBBMINI.

* Debian 8.3 jessie
* GCC 4.9
* Kernel 4.1 PREEMPT RT
* Devicetree for the BBBMINI is already loaded at startup.

## Prepare microSD with your host computer
1. Download Debian image [https://rcn-ee.com/rootfs/bb.org/testing/2016-02-26/console/BBB-eMMC-flasher-debian-8.3-console-armhf-2016-02-26-2gb.img.xz](https://rcn-ee.com/rootfs/bb.org/testing/2016-02-26/console/BBB-eMMC-flasher-debian-8.3-console-armhf-2016-02-26-2gb.img.xz)
2. Decompress image: `unxz BBB-eMMC-flasher-debian-8.3-console-armhf-2016-02-26-2gb.img.xz`
3. Copy image to microSDcard (>= 4GB): `sudo dd bs=4M if=./BBB-eMMC-flasher-debian-8.3-console-armhf-2016-02-26-2gb.img of=/dev/sdX` /dev/sdX should point to your microSD, be careful here!!! Use `lsblk` to figure out, which is your mircroSD.
The process can take 15-30 minutes depending on the speed of your microSD card.
4. `sync` and remove mircroSD 

## Install Debian to your BeagleBone eMMC
1. Plug prepared microSD into BeagleBone
2. While holding down the boot button, apply power to the board. If there is a newer Debian installed, holding down the boot button is not necessary.
3. Wait some minutes until Debian is installed (all four LEDs turned on).
4. Remove power.
5. Remove microSD.
6. Apply power again.
7. Connect to the BeagleBone `ssh debian@beaglebone`
8. Password `temppwd`
9. Update software: `sudo apt-get update && sudo apt-get upgrade -y`
10. Install software: `sudo apt-get install -y cpufrequtils g++ gawk git make ti-pru-cgt-installer device-tree-compiler screen python`
11. Update scripts: `cd /opt/scripts && sudo git pull`
12. Install RT Kernel: `sudo /opt/scripts/tools/update_kernel.sh --bone-rt-kernel --lts-4_1`
13. Add BBBMINI DTB: `sudo sed -i 's/#dtb=$/dtb=am335x-boneblack-bbbmini.dtb/' /boot/uEnv.txt`
14. Adjusting the BBB clock `sudo sed -i 's/GOVERNOR="ondemand"/GOVERNOR="performance"/g' /etc/init.d/cpufrequtils`
15. Reboot system: `sudo reboot`
16. Login again: `ssh debian@beaglebone`
17. Clone overlays: `git clone https://github.com/beagleboard/bb.org-overlays`
18. Change dir: `cd ./bb.org-overlays`
19. Update DTC: `./dtc-overlay.sh`
20. Build and install overlays: `./install.sh`
21. Add ADC DTBO: `sudo sed -i 's/#cape_enable=bone_capemgr.enable_partno=/cape_enable=bone_capemgr.enable_partno=BB-ADC/g' /boot/uEnv.txt`
22. Reboot system: `sudo reboot`
23. Login again: `ssh debian@beaglebone`
24. Clone ArduPilot code: `git clone https://github.com/diydrones/ardupilot.git`
25. Change dir: `cd ardupilot`
26. Init submodule: `git submodule init`
27. Clone submodule: `git submodule update`
28. Change dir: `cd Tools/Linux_HAL_Essentials/pru/rangefinderpru`
29. Build Rangefinder firmware: `make`
30. Install Rangefinder firmware: `sudo make install`
31. Your BeagleBone is now ready to use.

## Compile ArduPilot native on BeagleBone
1. `cd ardupilot`
2. `alias waf="$PWD/modules/waf/waf-light"`
3. `waf configure --board=bbbmini`
4. `waf` (take about 1h20m)

ArduCopter:

1. `cd build/bbbmini/bin`
2. `sudo ./arducopter` (plus parameter) 

ArduPlane:

1. `cd build/bbbmini/bin`
2. `sudo ./arduplane` (plus parameter) 

ArduRover:

1. `cd build/bbbmini/bin`
2. `sudo ./ardurover` (plus parameter) 

## Prepare your PC (Linux)
1. Install GIT and cross compiling tools: `sudo apt-get install git gawk g++-arm-linux-gnueabihf`

## Config