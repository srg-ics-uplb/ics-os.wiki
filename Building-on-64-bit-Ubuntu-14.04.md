####Introduction
Most computers nowadays are 64-bit systems. ICS-OS however is a 32-bit operating system. In order to build ICS-OS on 64-bit systems, the compiler/linker should generate 32-bit codes. In 64-bit Ubuntu 14.04, GCC by default use 64-bit. 




####Steps

1. Install gcc-multilib.
    
    `$sudo apt-get install gcc-multilib`

2. Download the latest release, currently this is v050615.
3. Overwrite Makefile with Makefile.Ubuntu_14.04_x86_64 as shown. Note that you should overwrite only the Makefile in the 'kernel' directory not the main Makefile. You do this also for contributed apps.

    `$cp Makefile.Ubuntu_14.04_x86_64 Makefile`

