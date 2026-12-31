# Notes HW02-uboot

## Task 1.1
 Added u-boot repo as submodule on my git, commiting tag v2026.10
 Added full clone, but discovered the option to shallow clone.
 https://graphite.com/guides/git-shallow-clone

 Question answer: The size occupied by the local repo, full clone a lot of space but also all the commit history of project, shallow, just the history of last commit.

## Task 1.2
 Read the file, using rpi_4_defconfig, using 64-bit version.

## Task 1.3 
 Already installed from previous homework assigment.
 
## Task 1.5
 export ARCH=arm64; export CROSS_COMPILE=aarch64-linux-gnu-

## Task 1.4
 mkdir build
 make O=build/ rpi_4_defconfig 

## Task 1.6
 Build, create uboot-build.log, copied dtc and uboot bin to part1 folder.
 Question answer: the patern has the SOC used in model, dash rpi, dash number of model, dash revision of model.The file for RPI2b is bcm2836-rpi-2-b.dtb

## Task 2.1
 Added as submodule of repo with command:
 git submodule add --depth 1 https://github.com/raspberrypi/firmware.git rpi_firmware

## Task 2.2
 Files copied to part2 folder (including u-boot file from part1)

 Question Answer: RPI4 uses fixup4.dat and start4.elf, we have different versions across models, because models uses differents SoCs, with different bootup codes.

## Task 2.3
 File created based on slides, and are inside part2 folder

## Task 2.4
 SD card formated with command
 sudo mkfs.vfat -F 32 -n boot /dev/sda1 

## Task 2.5
 All files form part2 folder copied to sdcard partition.

## Task 2.6
 Used picocom with tee to capture output, as above:

 picocom -b 115200 /dev/ttyUSB0 2<&1 | tee picocom_output.log

 File: picocom_output.log

## Extra
 - Saved environment in SD card with saveenv command.
 
