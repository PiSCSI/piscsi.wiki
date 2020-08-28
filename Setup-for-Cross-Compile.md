# Install toolchain
`sudo apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf binutils-arm-linux-gnueabihf`

# To compile....
## To build for whatever target you're currently on
`make ARCH= CROSS_COMPILE= `

## To build for x86_64 linux
`make ARCH=x86_64 CROSS_COMPILE=x86_64-linux-gnu-cpp`

## To explicitly build for ARM
`make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-`

