## Core
* Support for batching    
* Thread vectors, allowing easier thread management 

## I/O
* The DPDK version in mainline is very limited (no native multi-queue, you have to duplicate elements etc)

## Features
* The flow subsystem that comes from MiddleClick and allow to use many classification algorithm for new improved NAT, Load Balancers, DPI engine (HyperScan, SSE4 string search), Statistics tracking, etc 
* Many new elements
* Many elements made thread-safe and batch-native

## Default compilation options
* By defaults FastClick compiles with userlevel multithread. You still have to explicitely *--enable-dpdk* if you want fast I/O with DPDK (you do)  