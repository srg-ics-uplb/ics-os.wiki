(In progress..)

ICS-OS boots from a floppy image which is about 1.44M in size. For student projects that require additional storage for application data, an external disk image can be used by mounting it inside ICS-OS. A pre-built disk image, named c.img, is available in the extras folder in the source tree.

### Adding files to the image
The image must first be mounted:

    $mkdir mntc
    $sudo mount c.img mntc -tmsdos -oloop

You can now add files(use sudo to copy) in mnt. Once done, unmount.

    $sudo umount mnt

### Starting QEMU with the image

### Mounting the image 

