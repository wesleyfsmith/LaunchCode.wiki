# Emulating [Ubuntu](http://www.ubuntu.com/)

Ubuntu is a free GNU/Linux based operating system.  LaunchCode recommends you use Mac OS X or Ubuntu to develop meteor applications.

Ubuntu can be installed as a standalone operating system or emulated.  When emulated, Ubuntu runs on top of the host operating system as an application window that can be closed, minimized, hidden and relaunched just like any other application.  Installing an Ubuntu emulator is easier than dual-booting, but emulation is computationally intensive and requires fast hardware to provide a snappy user experience.  LaunchCode recommends you only emulate Ubuntu on computers with at least 8 GB of RAM and at least a dual-core CPU running at 2.5 GHz (take these specs with a grain of salt, every system is different).  If your machine isn't fast enough to emulate Ubuntu, you should dual-boot.

## Steps to emulate Ubuntu:
1. [Download](http://www.ubuntu.com/download/desktop) the Ubuntu ISO file for your platform
2. Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
3. Create a new Virtual Machine in VirtualBox and call it Ubuntu.  The default settings are all acceptable, but we advise you dedicate at least 4 GB of RAM to the virtual machine
4. Run the virtual machine and point the disk drive to the ISO file
5. Follow Ubuntu installation instructions on screen