FromDPDKDevice Element Documentation
====================================

NAME
----

**FromDPDKDevice** — Click element;
reads packets from network device using DPDK (user-level)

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
Integer or PCI address. Port identifier of the device or a PCI address in the
format fffff\:ff:ff.f
* QUEUE —
Integer. A specific hardware queue to use. Default is 0.
* N&#95;QUEUES —
Integer. Number of hardware queues to use. -1 or default is to use as many queues
as threads assigned to this element.
* PROMISC —
Boolean. FromDPDKDevice puts the device in promiscuous mode if PROMISC is
true. The default is false.
* BURST —
Integer. Maximal number of packets that will be processed before rescheduling.
The default is 32.
* MAXTHREADS —
Integer. Maximal number of threads that this element will take to read packets from
the input queue. If unset (or negative) all threads not pinned with a
ThreadScheduler element will be shared among FromDPDKDevice elements and
other input elements supporting multiqueue (extending QueueDevice)
* THREADOFFSET —
Integer. Specify which Click thread will handle this element. If multiple
j threads are used, threads with id THREADOFFSET+j will be used. Default is
to share the threads available on the device's NUMA node equally.
* NDESC —
Integer. Number of descriptors per ring. The default is 256.
* MAC —
Colon-separated string. The device's MAC address.
* MTU —
Integer. The maximum transfer unit of the device.
* MODE —
String. The device's Rx mode. Can be none, rss, vmdq, vmdq&#95;rss,
vmdq&#95;dcb, vmdq&#95;dcb&#95;rss. For DPDK version >= 20.02, flow&#95;disp is also
supported if FastClick was built with --enable-flow-api.
* FLOW&#95;RULES&#95;FILE —
String. For DPDK version >= 20.02, FastClick was built with --enable-flow-api,
and if MODE is set to flow&#95;disp, a path to a file with Flow Dispatcher rules
can be supplied to the device. These rules are installed in the NIC using
DPDK's flow API.
* FLOW&#95;ISOLATE —
Boolean. Requires MODE flow&#95;disp. Isolated mode guarantees that all ingress
traffic comes from defined flow rules only (current and future).
If ingress traffic does not match any of the defined rules, it will be
discarded by the NIC. Defaults to false.
* VF&#95;POOLS —
Integer. The number of virtual function pools to be used by VMDq.
* VF&#95;VLAN —
Vector of Integers. Contains the VLAN tags to be used for dispatching input
traffic using VLAN-based VMDq.
* PAUSE —
String. Set the device pause mode. "full" to enable pause frame for both
RX and TX, "rx" or "tx" to set one of them, and "none" to disable pause frames.
Do not set or choose "unset" to keep device current state/default.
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
* NUMA&#95;NODE —
Integer. Specify the NUMA node to undertake packet processing.
* RX&#95;INTR —
Integer. Enables Rx interrupts if non-negative value is given.
Defaults to -1 (no interrupts).
* SCALE —
String. Defines the scaling policy. Can be parallel or share.
Scaling is disabled by default.
* TIMESTAMP —
Boolean. Enables hardware timestamping. Defaults to false.
* VLAN&#95;FILTER —
Boolean. Per queue ability to filter received VLAN packets by the hardware. Defaults to false.
* VLAN&#95;STRIP —
Boolean. Per queue ability to strip VLAN header by the hardware in received VLAN packets. Defaults to false.
* VLAN&#95;EXTEND —
Boolean. Per queue ability to extend VLAN tagged packets via QinQ. Defaults to false.
* LRO —
Boolean. Enables hardware-based Large Receive Offloading (LRO).
When set to true, the NIC coalesces consecutive frames of the same flow into larger frames.
Defaults to false.
* JUMBO —
Boolean. Enables the reception of Jumbo frames by the hardware. Defaults to false.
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



    

* <strong>device</strong> (read-only) —
Returns the device number.
* <strong>duplex</strong> (read-only) —
Returns whether link is duplex (1) or not (0) for an active link (status is up).
* <strong>autoneg</strong> (read-only) —
Returns whether device supports auto negotiation.
* <strong>speed</strong> (read-only) —
Returns the device's link speed in Mbps.
* <strong>carrier</strong> (read-only) —
Returns the device's link status (1 for link up, otherwise 0).
* <strong>type</strong> (read-only) —
Returns the device's link type (only fiber is currently supported).
* <strong>xstats</strong> (read-only) —
Returns a device's detailed packet and byte counters.
* <strong>queue&#95;count</strong> (read-only) —
Returns the number of used descriptors of a specific Rx queue.
If no queue is specified, all queues' used descriptors are returned.
* <strong>queue&#95;packets</strong> (read-only) —
Returns the number of packets of a specific Rx queue.
If no queue is specified, all queues' packets are returned.
* <strong>queue&#95;bytes</strong> (read-only) —
Returns the number of bytes of a specific Rx queue.
If no queue is specified, all queues' bytes are returned.
* <strong>rule&#95;packet&#95;hits</strong> (read-only) —
Returns the number of packets matched by a specific rule.
If no rule number is specified, an error is returned (aggregate statistics not supported).
* <strong>rule&#95;byte&#95;count</strong> (read-only) —
Returns the number of bytes matched by a specific rule.
If no rule number is specified, an error is returned (aggregate statistics not supported).
* <strong>rules&#95;aggr&#95;stats</strong> (read-only) —
Returns aggregate rule statistics.
* <strong>active</strong> (read-only) —
Returns the status of the device (1 for active, otherwise 0).
* <strong>active/safe&#95;active</strong> (write-only) —
Sets the status of the device (1 for active, otherwise 0).
* <strong>count</strong> (read-only) —
Returns the number of packets read by the device.
* <strong>useful</strong> (read-only) —
Returns the number of useful runs of this device.
This number corresponds to the number of times that the element is successfully scheduled to receive input packets.
* <strong>useless</strong> (read-only) —
Returns the number of useless runs of this device.
This number corresponds to the number of times that the element is scheduled to receive input packets,
but no packets are being received (idle CPU spinning).
* <strong>reset&#95;counts</strong> (write-only) —
Resets "count" to zero.
* <strong>reset&#95;load</strong> (write-only) —
Resets load counters to zero.
* <strong>nb&#95;rx&#95;queues</strong> (read-only) —
Returns the number of Rx queues of this device.
* <strong>nb&#95;tx&#95;queues</strong> (read-only) —
Returns the number of Tx queues of this device.
* <strong>nb&#95;vf&#95;pools</strong> (read-only) —
Returns the number of Virtual Function pools of this device.
* <strong>nb&#95;rx&#95;desc</strong> (read-only) —
Returns the number of Rx descriptors of this device.
* <strong>mac</strong> (read-only) —
Returns the Ethernet address of this device.
* <strong>vendor</strong> (read-only) —
Returns the vendor of this device.
* <strong>driver</strong> (read-only) —
Returns the driver of this device.
* <strong>add&#95;mac</strong> (write-only) —
Sets the Ethernet address of this device.
* <strong>remove&#95;mac</strong> (write-only) —
Removes the Ethernet address of this device.
* <strong>vf&#95;mac&#95;addr</strong> (read-only) —
Returns the Ethernet addresses of the Virtual Functions of this device.
If JSON is supported, the return format is JSON, otherwise a string is returned.
* <strong>max&#95;rss</strong> (write-only) —
Reconfigures the size of the RSS table.
* <strong>hw&#95;count</strong> (read-only) —
Returns the number of packets received by this device, as computed by the hardware.
* <strong>hw&#95;bytes</strong> (read-only) —
Returns the number of bytes received by this device, as computed by the hardware.
* <strong>hw&#95;dropped</strong> (read-only) —
Returns the number of packets dropped by this device, as computed by the hardware.
* <strong>hw&#95;errors</strong> (read-only) —
Returns the number of errors of this device, as computed by the hardware.
* <strong>nombufs</strong> (read-only) —
Returns the number of mbufs allocated for this devce.
* <strong>rule&#95;add</strong> (write-only) —
Inserts a new rule into this device's rule table.
The format of the rule must comply with testpmd. If so, the rule is translated into DPDK's Flow API format.
For example: rule&#95;add ingress pattern eth / ipv4 src is 192.168.100.7 dst is 192.168.1.7 / udp src is 53 / end actions queue index 3 / count / end
A rule could be optionally prepended with the pattern 'flow create X' (where X is the correct port number), otherwise this pattern will be automatically prepended.
Upon success, the ID of the added rule is returned, otherwise an error is returned.
* <strong>rules&#95;del</strong> (write-only) —
Deletes a (set of) rule(s) from this device's rule table.
Rule numbers to be deleted are specified as a space-separated list (e.g., rules&#95;del 0 1 2).
Upon success, the number of deleted flow rules is returned, otherwise an error is returned.
* <strong>rules&#95;isolate</strong> (write-only) —
Enables/Disables Flow Dispatcher's isolation mode.
Isolated mode guarantees that all ingress traffic comes from defined flow rules only (current and future).
Usage:

        'rules_isolate 0' disables isolation.
        'rules_isolate 1' enables isolation.

* <strong>rules&#95;flush</strong> (write-only) —
Deletes all of the rules from this device's rule table.
Upon success, the number of deleted flow rules is returned.
* <strong>rules&#95;ids&#95;global</strong> (read-only) —
Returns a string of space-separated global rule IDs that correspond to the rules being installed.
* <strong>rules&#95;ids&#95;internal</strong> (read-only) —
Returns a string of space-separated internal rule IDs that correspond to the rules being installed.
* <strong>rules&#95;list</strong> (read-only) —
Returns the list of flow rules being installed along with statistics per rule.
* <strong>rules&#95;list&#95;with&#95;hits</strong> (read-only) —
Returns the list of flow rules being installed that exhibit at least one hit.
This list is a subset of the list returned by rules&#95;list handler.
* <strong>rules&#95;count</strong> (read-only) —
Returns the number of flow rules being installed.
* <strong></strong> —





SEE ALSO
--------

[DPDKInfo](DPDKInfo), [ToDPDKDevice](ToDPDKDevice)



Generated by click-elem2man from <code>[../elements/userlevel/fromdpdkdevice.hh:12](http://github.com/tbarbette/fastclick//blob/master/doc/../elements/userlevel/fromdpdkdevice.hh#L407)</code> on 2020/05/07.
