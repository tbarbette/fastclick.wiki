This tutorial is an introduction to userlevel FastClick. It does not especially focus on high-speed. For that, see [the high-speed I/O page](High-speed-I-O).

# Building FastClick
Configure and compile FastClick in userlevel mode, with multi-threading enabled.
```
./configure --enable-userlevel --disable-linuxmodule --enable-user-multithread
make
```

# Configuration
Click use simple configuration files that describe a pipeline of an element that packets must follow, more exactly, a graph.

Eg, the following configuration file :
```
FromDevice(eth0) -> Print -> Queue -> ToDevice(eth1)
```
Would produce an internal graph like this one :
TODO

That would display all packets coming from the interface eth0 and forward them through eth1. But let's not get ahead of ourselves. In this tutorial, we will only use virtual devices (host interfaces) so anyone can run these examples without needing multiple real network cards. 

[This link](https://www.bo-yang.net/2015/01/07/click-notes-click-language) will provide more informations about the Click language. You may probably to go through this resource at the end of the tutorial.

## A virtual ping responder
The first configuration will be one which create a virtual interface in your host, which will respond to pings to some addresses. 

The following configuration will create a virtual interface, print all packets sent from your computer to it, then discard them.
```
Idle -> tap :: KernelTap(10.100.0.1/24, DEVNAME vEth1) -> Print() -> Discard;
```
The Idle element is necessary because FastClick knows that the KernelTap element may receive packets (that would be sent to your host). If nothing was piped to the tap element, FastClick would refuse to run because it is most likely a misconfiguration. We therefore pipe the Idle element, that will be ... idle. But FastClick will see that some element is attached to tap, and therfore be happy.

TODO
Run config
ping 10.100.0.2

icmpresponder
TODO
