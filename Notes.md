Misc notes for myself:

 - when building on ARM (@router), `make ARCH=arm`, otherwise Makefile tries to find stuff for arch `armv7l`, which fails horribly (no such kernel arch)

```make
make ARCH=armv7l CROSS_COMPILE= -C /lib/modules/4.14.14-cm-fx6-8.0-00001-g43a9c1f450a0/build M=/root/rtl8812au-source  modules
make[1]: Entering directory '/root/kernel/linux-stable'
Makefile:631: arch/armv7l/Makefile: No such file or directory
make[1]: *** No rule to make target 'arch/armv7l/Makefile'.  Stop.
make[1]: Leaving directory '/root/kernel/linux-stable'
Makefile:1830: recipe for target 'modules' failed
make: *** [modules] Error 2
```