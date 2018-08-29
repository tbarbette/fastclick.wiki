FastClick can be used as a very efficient and high-speed traffic generator/replay and/or sink.

This descriptions presents the different examples available in the repository by order of complexity.

# Single side UDP generator, single-threaded, L2

The pktgen-l2.click configuration available in the repository under `conf/fastclick/` (online at [https://github.com/tbarbette/fastclick/blob/master/conf/fastclick/pktgen-l2.click]) show an example configuration to generate UDP packets using FastUDPFlows, then replay the generated packets multiple time from memory, sending the packets with DPDK.

While FastUDPSource could be directly piped to ToDPDKDevice, the ReplayUnqueue elements allows much faster replay from memory. Especially when using QUICK_CLONE 1 and DPDK that will allow to duplicate packets using DPDK's reference counting.

# Single side UDP tester (generator to sink), single-threaded (but one per side), L2

The tester-l2.click configuration available in the repository under `conf/fastclick/` (online at [https://github.com/tbarbette/fastclick/blob/master/conf/fastclick/tester-l2.click]).

This configuration includes a generator and a sink, so somehow packets are expected to come back.


