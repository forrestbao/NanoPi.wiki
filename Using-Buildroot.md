#Introduction#

**Currently a work in progress**

Buildroot is a suite of tools for compiling a complete Linux based operating system, including bootloader, kernel and root file system. With a little configuration, it will stream line the process of creating an OS to your exacting specifications. This page will describe how to configure [Buildroot](http://buildroot.uclibc.org/) and compile everything, including bootloader, Linux kernel and root FS. 

##Useful Links##
 * [Buildroot User Manual](http://buildroot.uclibc.org/downloads/manual/manual.html)
 * [Buildroot Mailling List](http://lists.busybox.net/pipermail/buildroot/)
 * On IRC #buildroot chat.freenode.net

##Prerequisites##
* Linux based computer system.
* [Buildroot sources](http://buildroot.uclibc.org/download.html).
    * As of this writing 2015.05 is the latest stable release.
    * Using Git: git clone git://git.buildroot.net/buildroot
        * git checkout tags/2015.05 (Unnecessary if you want the nightly build)
    * Direct download: [Buildroot 2015.05](http://buildroot.uclibc.org/downloads/buildroot-2015.05.tar.gz)
* Host computer dependencies
    * [Buildroot Requirements](http://buildroot.uclibc.org/downloads/manual/manual.html#requirement)
        * Mandatory Packages: Make sure all are installed on your system.
        * Optional Packages
             * Config Interface: ncurses5 and ncurses5-dev.
             * Source Fetching: More than likely, you'll need all of them at some point.

#Installation#
After downloading the sources for Buildroot, use a terminal to change directories into the Buildroot source directory, from here run the command:

    make menuconfig

This brings up the configuration menu.

* Up/down buttons move the cursor.
* Space bar toggles selection.
* Tab or right/left buttons moves between commands.
* Enter executes commands or enters sub menu ---> options.

#Configuration#
Configuration options are generally entering a string value, selecting from a multiple choice block, or just selecting the option.

Settings are shown in their make menuconfig hierarchy.

* Values in parenthesis are the values that should be selected or typed in that option setting.
* [*] denotes that option should be selected.
* A trailing "--->" indicates that option links to a sub menu.

##U-Boot##
These are the necessary settings for Buildroot to compile U-Boot for the NanoPi, the rest of the options should be left blank, not selected or left unchanged.

* Bootloaders --->
     * [*] U-Boot
         * Build system(Legacy) --->
         * (nanopi) U-Boot board name
         * U-Boot Version (Custom Git repository)  --->
         * (https://github.com/friendlyarm/uboot_nanopi.git) URL of custom repository  
         * (nanopi) Custom repository version
         * U-Boot binary format (u-boot.bin)  --->

##Kernel##
These are the necessary settings for Buildroot to compile the Linux kernel for the NanoPi, the rest of the options should be blank, not selected or left unchanged.

* [*] Linux Kernel
    * Kernel version (Custom Git repository)  --->
    * (https://github.com/friendlyarm/linux-4.x.y.git) URL of custom repository
    * (nanopi-v4.1.y) Custom repository version
    * (nanopi) Defconfig name
