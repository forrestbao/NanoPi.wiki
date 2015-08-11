#Using Buildroot#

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