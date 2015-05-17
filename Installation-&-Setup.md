To use AECLogger, you have to compile the C-program on you linux-board. Most of the linux-images used for RaspberryPI & Co. already include the necessary packages for compiling the program, nevertheless, these are the steps to check (or setup the environment) : 

First of all create a directory, where you want to place the AECLogger - this is our working directory for the next steps e.g.:

    mkdir /home/root/aeclogger
    cd /home/root/aeclogger



Update the repositories:

    apt-get update

Install build-essential (compiler, linker ....)

    apt-get install build-essential

Install zlib (compression-library - usually already installed)

    apt-get install zlib1g zlib1g-dev

Next step is to get the source from Github. To avoid installing the complete git-package we just download the source:

    wget --no-check-certificate https://github.com/akrypth/aeclogger/tarball/master

If wget is not already installed on your machine enter `apt-get install wget` and redo the above step

Unpack the downloaded master archive

   tar -xzf master

this will create a subdirectory `akrypth-aeclogger-something`. (check with `ls -la `) Change to that directory `cd akrypth-aeclogger-something`.

Compile the code:

    gcc -O2 -c -Wno-unused-result -o main.o main.c
    gcc -O2 -o aeclogger main.o  -lz
    strip  --strip-unneeded  aeclogger

Done !
