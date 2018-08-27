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

To run the configutation, assuming you put the content of the block above in a file named FILE, you can launch :
```
sudo bin/click CONFIG
```
SuperUser is needed to create the TAP device. Click himself does not require root access.
At this point, you will ptobably see some packets going through. Your host is probably sending DHCP requests, LLDP paquets, etc.

If you try to ping a host on the subnet of this TAP interface, packets will appear in Click. Eg  : 
```
ping 10.100.0.2
```
Will display lines like this one : 
TODO
But those packets are not ICMP, they are ARP packets trying to find the MAC address of 10.100.0.2. Therefore our configuration needs to be able to respond to ARP packets before ICMP ones.

```
Idle -> tap :: KernelTap(10.100.0.1/24, DEVNAME vEth1) ; 
tap -> c :: Classifier(12/0806 20/0001, 12/0806 20/0002, 12/0800, -);

//Answer to ARP requests
c[0] -> ARPResponder( $ip  $mac)  -> tap ;
//Discard ARP replies for now
c[1] -> Discard;
//Print IP packets
c[2] -> Print -> Discard;
```
Now, Click will get the ARP request, answer to it and then you'll see the proper ICMP echo request.

Now, let's focus on the ICMP responder.
```
Idle -> tap :: KernelTap(10.100.0.1/24, DEVNAME vEth1) ; 
tap -> c :: Classifier(12/0806 20/0001, 12/0806 20/0002, 12/0800, -);

//Answer to ARP requests
c[0] -> ARPResponder( $ip  $mac)  -> tap ;
//Discard ARP replies for now
c[1] -> Discard;
//Print IP packets
c[2] -> Strip(14) -> CheckIPheader -> ip  :: IPClassifier(proto icmp && icmp type echo, -) ; 
ip[0] -> ICMPPingResponder -> tap;
ip[1] -> IPPrint -> Discard;
```

TODO
