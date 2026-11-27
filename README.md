# Lab 4: Linux Kernel Module (`hello`)

Модифікований модуль ядра Linux для архітектури ARMv7 з параметром `count` (`uint`, за замовчуванням `1`), валідацією значень та збереженням часових міток подій (`ktime_t`) у списку ядра.

## Збирання
export ARCH=arm
export PATH=/opt/gcc-arm-8.3-2019.03-x86_64-arm-linux-gnueabihf/bin:$PATH
export CROSS_COMPILE="arm-linux-gnueabihf-"
export KDIR="$HOME/repos/linux-stable"
make
