FromDPDKDevice Element Documentation
====================================

NAME
----

**FromDPDKDevice** — Click element;
reads packets from network device using Intel's DPDK (user-level)

SYNOPSIS
--------

FromDPDKDevice(PORT &#91;, QUEUE, N&#95;QUEUES, <em>keywords</em> PROMISC, BURST, NDESC&#93;)

<strong>Ports</strong>: no inputs, 1 output<br />
<strong>Processing</strong>: push<br />
<strong>Drivers</strong>: userlevel<br />

DESCRIPTION
-----------

Reads packets from the network device with DPDK port identifier PORT.

On the contrary to FromDevice.u which acts as a sniffer by default, packets
received by devices put in DPDK mode will NOT be received by the kernel, and
will thus be processed only once.

To use RSS (Receive Side Scaling) to receive packets from the same device
on multiple queues (possibly pinned to different Click threads), simply
use multiple FromDPDKDevice with the same PORT argument. Each
FromDPDKDevice will open a different RX queue attached to the same port,
and packets will be dispatched among the FromDPDKDevice elements that
you can pin to different thread using StaticThreadSched.

Arguments:

    

* PORT —
Integer or PCI address.  Port identifier of the device, or a PCI address in the
format fffff\:ff:ff.f
* QUEUE —
Integer.  A specific hardware queue to use. Default is 0.
* N&#95;QUEUES —
Integer.  Number of hardware queues to use. -1 or default is to use as many queues
as threads assigned to this element.
* PROMISC —
Boolean.  FromDPDKDevice puts the device in promiscuous mode if PROMISC is
true. The default is false.
* BURST —
Integer.  Maximal number of packets that will be processed before rescheduling.
The default is 32.
* MAXTHREADS —
Maximal number of threads that this element will take to read packets from
the input queue. If unset (or negative) all threads not pinned with a
ThreadScheduler element will be shared among FromDPDKDevice elements and
other input elements supporting multiqueue (extending QueueDevice)
* THREADOFFSET —
Specify which Click thread will handle this element. If multiple
j threads are used, threads with id THREADOFFSET+j will be used. Default is
to share the threads available on the device's NUMA node equally.
* NDESC —
Integer.  Number of descriptors per ring. The default is 256.
* MAC —
Colon-separated string. The device's MAC address.
* MTU —
Integer. The maximum transfer unit of the device.
* PAUSE —
String. Set the device pause mode. "full" to enable pause frame for both RX and TX, "rx" or "tx" to set one of them, and "none" to disable pause frames. Do not set or choose "unset" to keep device current state/default.
* ALLOW&#95;NONEXISTENT —
Boolean.  Do not fail if the PORT does not exist. If it's the case the task
will never run and this element will behave like Idle.
* RSS&#95;AGGREGATE —
Boolean. If True, sets the RSS hash into the aggregate annotation
field of each packet. Defaults to False.
* PAINT&#95;QUEUE —
Boolean. If True, sets the hardware queue number into the paint annotation
field of each packet. Defaults to False.
* NUMA —
Boolean. If True, allocates CPU cores in a NUMA-aware fashion.
* ACTIVE —
Boolean. If False, the device is only initialized. Use this when you want
to read packet using secondary DPDK applications.
* VERBOSE —
Boolean. If True, more detailed messages about the device are printed to
the stdout. Defaults to False.

This element is only available at user level, when compiled with DPDK
support.


EXAMPLES
--------



      FromDPDKDevice(3, QUEUE 1) -> ...




ELEMENT HANDLERS
----------------



    

* <strong>count</strong> (read-only) —
Returns the number of packets processed by this FromDPDKDevice
* <strong>reset&#95;count</strong> (write-only) —
Resets "count" to zero.
* <strong>hw&#95;count</strong> (read-only) —
Returns the amount of packets received by the whole device.
* <strong>hw&#95;bytes</strong> (read-only) —
Returns the amount of bytes received by the whole device.
* <strong>hw&#95;dropped</strong> (read-only) —
Returns the amount of packets dropped by the device.
* <strong>hw&#95;errors</strong> (read-only) —
Returns the amount of packets dropped because of error by the device.
* <strong>device</strong> (read-only) —
Returns the DPDK port id.
* <strong>duplex</strong> (read-only) —
Returns the current duplex mode
* <strong>autoneg</strong> (read-only) —
Tells if autonegotiation is activated. Only available with DPDK 16.04+
* <strong>speed</strong> (read-only) —
Returns the device current speed (eg 100Gbits/s)
* <strong>carrier</strong> (read-only) —
Tells the current link status.
* <strong>xstats</strong> (read-only) —
Returns the DPDK device's extended statistics. If a parameter is given, will
return the value for the specific name only. If no parameter, will return
the current value for all statistics.
* <strong>active</strong> —
Pause/unpause the reception of packets in this FromDPDKDevice.
* <strong>nb&#95;rx&#95;queues</strong> (read-only) —
Returns the number of RX queues
* <strong>nb&#95;tx&#95;queues</strong> (read-only) —
Returns the number of TX queues
* <strong>mac</strong> (read-only) —
Returns the device main MAC address
* <strong>add&#95;mac</strong> (write&#95;only) —
Allows to add other MAC addresses to the device
* <strong>remove&#95;mac</strong> (write&#95;only) —
Allows to remove MAC addresses added using add&#95;mac.
* <strong>burst</strong> —
Returns the amount of packets read in one go by this element. Contrary to
the BURST parameter, this value is not checked. Eg each device generally have
a minimal and a maximal value for BURST. A value between 4 and 256 is safe.




SEE ALSO
--------

[DPDKInfo](DPDKInfo), [ToDPDKDevice](ToDPDKDevice)



Generated by click-elem2man from <code>[../elements/userlevel/fromdpdkdevice.hh:12](https://github.com/tbarbette/fastclick/blob/master/doc/../elements/userlevel/fromdpdkdevice.hh#L141)</code> on 2018/10/03.
