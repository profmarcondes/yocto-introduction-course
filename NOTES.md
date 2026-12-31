# My Notes

git shallow clones ... -> https://graphite.com/guides/git-shallow-clone

Course site -> https://iomico.thinkific.com/hub

RPI4 - GPIO 14 e 15
https://pinout.xyz/pinout/uart

###
parted /dev/sdx --script mklabel msdos mkpart primary fat32 1MiB 100%
mkfs-vfat -F 32 /dev/sdx1

start4.elf and fixup4.dat
overlays/disable-bt.dtbo
bcm2711-rpi-4-b.dtd

cat > config.txt << 'EOF'
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
EOF

----
#Update branchs from forked repo.

# Add upstream (one-time setup)
git remote add upstream https://github.com/original-owner/repo.git

git remote add upstream https://github.com/iomico/yocto-introduction-course.git

# Fetch and create a local branch tracking upstream's "feature-x"
git fetch upstream feature-x
git checkout -b feature-x upstream/feature-x

# Push to your fork
git push -u origin feature-x  

======

Homework flows

git clone repo
cd repo
git swich -c assigment-02 origin/l2-homework
# make your hw on 02-uboot (separate folder)
git add 02-uboot
git commit -m "Add U-Boot assigment deliverables"
git tag -a hw02-uboot -m "Assigment 02 - U-Boot"
git push -u origin assignment-02
git push origin hw02-boot 
