Make file no longer supports 32-bit build environment.

#### Introduction

Most computers nowadays are 64-bit systems. ICS-OS however is a 32-bit operating system. In order to build ICS-OS on 64-bit systems, the compiler/linker should generate 32-bit codes. In 64-bit Ubuntu 14.04, GCC by default use 64-bit. To generate 32-bit code, `gcc-multilib` package should be installed. We also need to provide additional flags to GCC to force it to generate 32-bit code. 

Original Makefile:
```
CC=gcc
CFLAGS=-w  -nostdlib -fno-builtin -ffreestanding -c
...
Kernel32.bin:
	ld -T lscript.txt -Map mapfile.txt
```

Updated Makefile.Ubuntu_14.04_x86_64:
```
CC=gcc
CFLAGS=-fgnu89-inline -m32 -w -nostdlib -fno-builtin -ffreestanding -c
...
Kernel32.bin:
	ld -melf_i386  -T lscript.txt -Map mapfile.txt
```
Notice the "-m32" and "-melf_i386" flags in Makefile.Ubuntu_14.04_x86_64. These are the 
main differences from the original Makefile. "-m32" tells the compiler to generate 32-bit code and 
"-melf_i386" tells the linker to generate 32-bit executables.

#### Steps

1. Install gcc-multilib.
    
    `$sudo apt-get install gcc-multilib`

2. Download the [latest](https://github.com/srg-ics-uplb/ics-os/releases/latest) release, currently this is v050615.
3. Overwrite Makefile with Makefile.Ubuntu_14.04_x86_64 as shown. Note that you should overwrite only the Makefile in the 'kernel' directory not the main Makefile. You do this also for contributed apps.

    `$cp Makefile.Ubuntu_14.04_x86_64 Makefile`

