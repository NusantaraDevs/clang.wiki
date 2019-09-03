## Simple guide to use this llvm toolchains.

* step 1.
`export ARCH=arm64 && export KBUILD_BUILD_USER=$user && export KBUILD_BUILD_HOST=$hostname && export LD_LIBRARY_PATH="PATH/TO/nusantaraclang/bin/../lib:$PATH"`

* step 2.
`make -C $(pwd) -j$(nproc) O=out nama_defconfig`

* step 3.
`PATH="PATH/TO/nusantaraclang/bin:${PATH}" && make -j$(nproc) O=out ARCH=arm64 CC=clang CLANG_TRIPLE=aarch64-linux-gnu- CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabi-`