# Circular buffer in C

A fixed-size buffer that several threads can share safely, built three ways for an undergraduate operating systems course at UMBC. By Peter Ngaba.

| Folder | What it adds |
|---|---|
| [`buffer/`](buffer/) | A basic circular buffer |
| [`prodcon_sem/`](prodcon_sem/) | Producers and consumers kept in step with semaphores |
| [`prodcon_mon/`](prodcon_mon/) | The same problem solved with condition variables |

The first two also have Linux kernel versions, written as system calls.

## Run it

    make -f Makefile.portfolio runtime-test

This builds and runs short tests of the three user-space versions. The kernel versions need a custom Linux kernel and are not built here.
