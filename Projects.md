**FastClick** is an ever evolving project since the original [ANCS paper](https://orbi.uliege.be/handle/2268/181954). For example, the research package contains ongoing work on multi-threading elements while the [github projects page](https://github.com/tbarbette/fastclick/projects) contains ideas for future improvements.

## Academic work using FastClick as their dataplane
* **[MiddleClick](https://orbi.uliege.be/handle/2268/223111)** is available as a FastClick branch and focuses on providing efficient flow-based service chaining. 

* **[Beamer](https://github.com/beamer-lb/)** is using FastClick for its high-speed stateless load-balancer dataplane implementation.

* **Metron** is another FastClick branch that combines a DPDK-based FastClick agent with a [controller](https://github.com/gkatsikas/onos/tree/metron-ctrl-1.14.0), based on [ONOS](https://onosproject.org/) and the [ONOS server device drivers](https://wiki.onosproject.org/display/ONOS/Server+Device+Driver+Tutorial). Metron (i) offloads service chains' classification operations into programmable hardware (i.e., OpenFlow switches and/or server network cards) and (ii) performs accurate packet dispatching (using tags) to _eliminate_ _inter-core communication_. Metron achieves ultra efficient packet processing at the speed of the underlying hardware. 
In our [USENIX NSDI 2018 paper](https://www.usenix.org/conference/nsdi18/presentation/katsikas) we demonstrated how Metron realizes deep packet inspection at 40 Gbps (on top of an OpenFlow switch and 4x10 GbE Intel NICs) and stateful service chains at the speed of a 100 GbE Mellanox ConnectX-4 NIC.

* **[SplitBox](https://dl.acm.org/doi/abs/10.1145/2940147.2940150)** uses FastClick for its privacy-preserving firewall dataplane.

* **RSS++** is a Metron branch that performs load and state-aware intra-server load-balancing. [RSS++](https://github.com/rsspp) works by _tweaking NICs' RSS indirection tables_. To do so, RSS++ monitors the load of each RSS bucket and solves an optimization problem to re-assign RSS buckets to different CPU cores. Moreover, RSS++ proposes a state migration algorithm to avoid synchronization problems when rebalancing. RSS++ can load-balance either FastClick applications or _any socket application_ by attaching to XDP using BPF code and ethtool to change the indirection table. This is NOT Click in Kernel mode, it only uses standard APIs to communicate with the Kernel.
In our [ACM CoNEXT 2019 paper](https://conferences2.sigcomm.org/co-next/2019/#!/program) we demonstrated how  RSS++ evenly balances 100 Gbps of iperf traffic across 12 CPU cores of an 18-core server, while a regular RSS-based iperf server requires the entire processing capacity (i.e., 18 cores). RSS++ not only saves 6 CPU cores (a third of the server's capacity) but also dramatically reduces the tail latency of the iperf server by 4.5x. Find more exciting results in our [paper](http://kth.diva-portal.org/smash/get/diva2:1371780/FULLTEXT01.pdf).

* **[Cheetah](https://github.com/cheetahlb/)** is a load-balancer presented at NSDI'20. Cheetah is a new load balancer that solves the challenge of remembering which connection was sent to which server without the traditional trade off between uniform load balancing and efficiency. Cheetah is up to 5 times faster than stateful load balancers and can support advanced balancing mechanisms that reduce the flow completion time by a factor of 2 to 3x without breaking connections, even while adding and removing servers.

* **[ddio-bench](https://github.com/aliireza/ddio-bench)** uses FastClick and Metron to measure the performance Data Direct I/O (DDIO) technology in different scenarios.

* **[CrossRSS](https://www.tombarbette.be/crossrss/)** uses FastClick for its simulations.

* **[PacketMill](https://people.kth.se/~farshin/documents/packetmill-asplos21-extended_abstract.pdf)** due to appear at ASPLOS'21 is boosting performance of network packet processing frameworks by melting the driver and the pipeline together.

## Academic work using FastClick only as a point of comparison
Contrary to the previous section, these papers only run FastClick as a point of comparison.

* [Comparing the performance of state-of-the-art software switches for NFV](https://www.researchgate.net/profile/Tianzhu_Zhang6/publication/337775257_Comparing_the_performance_of_state-of-the-art_software_switches_for_NFV/links/5dec0f4f299bf10bc3495146/Comparing-the-performance-of-state-of-the-art-software-switches-for-NFV.pdf) compares FastClick with others frameworks such as VPP and BESS. VPP shows generally lower performance. BESS is generally performing faster, but also has less features.
* [mmb](https://arxiv.org/pdf/1904.11277.pdf) is an arxiv paper which compares to FastClick here and there as part of the evaluation of their technique to build a stateless and stateful matching algorithm. Forwarding performance are similar. The firewall is performing worst because of the algorithm used in Click is an LPM as stated in 4.3.2 and authors actually use a 5-tuple match which is a very different, much more limited kind of matching. So the performance is not really linked to FastClick's technologies. Authors should have reimplemented a firewall as they did for XDP for a fair comparison.
Similarly, the stateful matching is supplementary to the firewall, and is slowed down by it by an unknown factor. Recent work on FlowIPManager+FlowIPNAT will allow "thread-safe" and much more efficient multi-threading than IPRewriter. Though, using per-thread NAT is still a better approach, allowed by recent NICs as they can ensure returning packets go on the right core (symmetric 2-tuple RSS or port range classification).

## Complete citation list
The complete publication list mentioning FastClick can be found at [google scholar's FastClick citations](https://scholar.google.be/scholar?cites=7779603294942528195)

## Companies using (Fast)Click

There are at least 3 companies using Click internally, sometimes with some bits of FastClick, but none specifically state it officially. It's more than probable more companies use it...
