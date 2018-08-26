This tutorial is an introduction to userlevel FastClick. It does not especially focus on high-speed. Once accustomed to the usage of FastClick, see [the high-speed I/O page](High-speed-I-O) for high-speed considerations.

# Building FastClick
Configure and compile FastClick in userlevel mode, with multi-threading enabled.
```
./configure --enable-userlevel --disable-linuxmodule --enable-user-multithread
make
```
FastClick will be built in bin/click, `sudo make install` will make it available system-wide.

# Configuration files
FastClick uses simple configuration files that describe a pipeline of elements packets must follow, more exactly, a graph.

Eg, the following configuration file :
```
FromDevice(eth0) -> Print -> Queue -> ToDevice(eth1)
```
Would produce an internal graph like this one :
TODO

Elements are piped together using the `->`arrow syntax. Elements can be named using the syntax `name  ::  Element(...)`. The following configuration is identical to the first one  : 

```
fd  :: FromDevice(eth0);
td  :: ToDevice(eth1);
fd -> p :: Print -> Queue -> td ; 
```

Running Click with those configurations would display all packets coming from the interface eth0 and forward them through eth1. But let's not get ahead of ourselves. In the first part of this tutorial, we will only use virtual devices (host interfaces) so anyone can run these examples without the need for multiple real network cards. 

[This link](https://www.bo-yang.net/2015/01/07/click-notes-click-language) will provide more informations about the Click language. You may want to go through this resource at the end of the tutorial.

## A virtual ping responder
The first configuration will be one which create a virtual interface in your host, which will respond to pings to some addresses. 

The following configuration will create a virtual interface, print all packets sent from your computer to it, then discard the packets.
```
Idle -> tap :: KernelTap(10.100.0.1/24, DEVNAME vEth1) -> Print() -> Discard;
```
The Idle element is necessary because Click knows that the KernelTap element may receive packets (that would be sent to your host). If nothing was piped to the tap element, Click would refuse to run because it is most likely a misconfiguration. We therefore pipe the Idle element, that will be ... idle. But Click will see that some element is attached to tap, and therfore be happy.

TODO
Run config
ping 10.100.0.2

icmpresponder
TODO
