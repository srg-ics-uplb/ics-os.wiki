(Work in progress...)

# 1. Introduction
This guide is for software developers who would like to develop applications for ics-os.
It is assumed in this guide that you have downloaded a copy of the source code for ics-os and has successfully run ics-os on an emulator (see [Downloading and Installing](https://github.com/srg-ics-uplb/ics-os/wiki/Downloading-and-Installing)).

In the ics-os directory you will find two folders relevant to application development,
`sdk` and `contrib`.

# 2. Tutorial
Let us write an application that prompts the user to enter his name and greet the user.

Go to the `contrib` folder in ics-os.

```
$cd contrib
```

Inside the directory you will find a folder named `hello`. Copy this folder to `greeter`.

```
$cp -r hello greeter
```

Rename `hello.c` to `greeter.c`.

```
$cd greeter
$mv hello.c greeter.c
```

Replace the main function of `greeter.c` with the following:

```
int main()
{
   char name[30];
   printf("Please enter your name: ");
   gets(name);
   printf("Hello there %s!\n",name);
   return 0;
}
```

Replace the contents of `Makefile` with the following. (NOTE: When using 64-bit systems please read 
[Building on 64 bit Ubuntu 14.04](https://github.com/srg-ics-uplb/ics-os/wiki/Building-on-64-bit-Ubuntu-14.04))

```
CC=gcc
ICSOS_ROOT=../..
SDK=../../sdk
CFLAGS=-nostdlib -fno-builtin -static
LIBS=$(SDK)/tccsdk.c $(SDK)/libtcc1.c $(SDK)/crt1.c
EXE=greeter.exe

$(EXE): greeter.c
        $(CC) $(CFLAGS) -o${EXE} greeter.c $(LIBS)

install: $(EXE)
        cp $(EXE) $(ICSOS_ROOT)/apps

uninstall:
        rm $(ICSOS_ROOT)/apps/$(EXE)

clean:
        rm $(EXE)
```

Build and install the application

```
$make
$make install
```

Install application in ics-os disk image.
```
$cd ../../
$sudo make install
```

Run `qemu`
```
$qemu-system-i386 -fda ics-os-floppy.img
```
When inside ics-os, go to the apps folder and run greeter.exe

```
/icsos/ %cd apps
/icsos/apps/ %greeter.exe 

```