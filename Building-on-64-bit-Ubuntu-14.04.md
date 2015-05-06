1. Install gcc-multilib.
    
    `$sudo apt-get install gcc-multilib`

2. Download the latest release, currently this is v050615.
3. Overwrite Makefile with Makefile.Ubuntu_14.04_x86_64 as shown. Note that you should overwrite only the Makefile in the 'kernel' directory the the main Makefile. You do this also for contributed apps.

    `$cp Makefile.Ubuntu_14.04_x86_64 Makefile`

