FastClick can be used as a very efficient and high-speed traffic generator/replay and/or sink.

This description presents the different examples available in the repository by order of complexity.

# Single side UDP generator, single-threaded, L2

The pktgen-l2.click configuration available in the repository under `conf/pktgen/` ([online](https://github.com/tbarbette/fastclick/blob/master/conf/pktgen/pktgen-l2.click)) shows an example configuration to generate UDP packets using FastUDPFlows, then replay the generated packets multiple time from memory, sending the packets with DPDK.

While FastUDPSource could be directly piped to ToDPDKDevice, the ReplayUnqueue elements allows much faster replay from memory. Especially when using QUICK_CLONE 1 and DPDK that will allow to duplicate packets using DPDK's reference counting.

It is called "single side" because it is only generating packets from one port, one side of the "connection".

# Single side UDP tester (generator to sink), single-threaded (but one per side), L2

The tester-l2.click configuration is available in the repository under `conf/pktgen/` ([online](https://github.com/tbarbette/fastclick/blob/master/conf/pktgen/tester-l2.click)).

This configuration includes a generator and a sink, so somehow packets are expected to come back.

# Double side UDP tester (generator to sink and sink to generator), single-threaded (but one per side), L2

The tester-l2-dual.click configuration available in the repository under `conf/pktgen/` ([online](https://github.com/tbarbette/fastclick/blob/master/conf/pktgen/tester-l2-dual.click)).

This configuration is similar to the previous one but is dual-sided, both ports include a generator and a sink.

The tester-l2-dual-loop.click ([online](https://github.com/tbarbette/fastclick/blob/master/conf/pktgen/tester-l2-dual-loop.click)) configuration is similar to the dual version, but repeats the test for every packet length from 60 bytes to 1500. While this is interesting to learn the power of the Script element, you should use another tool such as [NPF](https://github.com/tbarbette/npf/) to repeat your experiment multiple times for multiple whatever parameters (such as packet size which is only one important one), compute average, median, stderr, etc...






