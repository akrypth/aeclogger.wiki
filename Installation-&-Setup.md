To use AECLogger, you have to compile the C-program on you linux-board. Most of the linux-images used for RaspberryPI & Co. already include the necessary packages for compiling the program, nevertheless, these are the steps to check (or setup the environment) : 

Update the repositories:

    apt-get update

Install build-essential (compiler, linker ....)

    apt-get install build-essential

Install zlib (compression-library - usually already installed)

    apt-get install zlib1g zlib1g-dev