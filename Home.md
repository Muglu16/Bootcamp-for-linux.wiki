Welcome to the Bootcamp-for-linux wiki!


First you download the installer.exe 

the installer sees from windows recisteries what kind of hardware you have. You import a iso or choose supported distro from the list. When we see hardware that which drivers aren't in kernel yet. We can make a installer that adds the kernel extensios to the installers kernel. It can easily be able to install all popular legacy drivers, whihc aren't in the kernel pre installation. If we can edit the iso kernel version we could make this thing install drivers automatically. Linux kernel is allowed to run on windows whit their systems so adding kernel modules to the iso shouldn't be hard.
Installer makes FAT partition. It installs the modified iso to there as a bootable usbe. Then we reboot and boot to the partiotion. After booting to the linux partition the potential kernel modification may take place, if we can't do it before booting here while windows is running. You may install it along side windows. The installer asks you to either delete windows or make an other partition whit EXT and install it slef there. 
I haven't figured out how to delete the FAT partition yet, whitout modifien the distro. Could a kernel module be enough?

If you think this wouldn't work, or think this wouldn't work error free; tell why please.