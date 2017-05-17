(In progress..)

ICS-OS boots from a floppy image which is about 1.44M in size. For student projects that require additional storage for application data, an external disk image can be used by mounting it inside ICS-OS. A pre-built disk image, named c.img, is available in the extras folder in the source tree.

### Adding files to the image
The image must first be mounted:

    $mkdir mntc
    $sudo mount c.img mntc -tmsdos -oloop

You can now add files (use sudo to copy) in the mntc folder. Once done, unmount mntc.

    $sudo umount mntc

### Starting ICS-OS with the extra disk image

    $qemu-system-i386 -fda ics-os-floppy -hda c.img -boot a

### Mounting the image 
Within ICS-OS, first identify the device name.

    %lsdev

Do the mount

    %mount fat hdp0 mnt
    %cd mnt
    %ls

NOTE: Always perform mount every time you start/restart ICS-OS. Also, the mounted filesystem is READ-ONLY.  


