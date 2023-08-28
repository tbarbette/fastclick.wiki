**FastClick** is an ever evolving project since the original [ANCS paper](https://orbi.uliege.be/handle/2268/181954). For example, the research package contains ongoing work on multi-threading elements while the [github projects page](https://github.com/tbarbette/fastclick/projects) contains ideas for future improvements.

## Academic work using FastClick as their dataplane or as prototype/demonstrator

* **[2023 - ShRing](https://www.usenix.org/system/files/osdi23-pismenny.pdf)** shares each Rx ring among several cores when networking memory bandwidth consumption is high consequently, shRing increases the throughput of NFV workloads by up to 1.27x

* **[2023 - LemonNFV](https://www.usenix.org/system/files/nsdi23-li-hao.pdf)** LemonNFV loads NFs into a single process down to the binary level, schedules them using an intercepted I/O, and isolates them with the help of a restricted memory allocator. Experiments show that LemonNFV can consolidate 5 complex NFs without modifying the native code.

* **[2023 - P4SFC](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9743611&casa_token=H79jSlJrm5YAAAAA:SEqeF11NteOvO60MwHIBo3g0fZnE-F9gwW365Krou4eVwnZbhTeOdXPMoz7VcpDxMbf5ZGbw9yi-&tag=1)** Offloads some portion of NFV chains in a P4 switch. Some part might still need to run in FastClick, so we classify it here.

* **[2023 - Ribosome](https://www.usenix.org/conference/nsdi23/presentation/scazzariello)** uses a P4 switch to store payload on unused memory of servers through RDMA while processing only headers on a P4 switch, enabling terabit-worth of data analysis on a single server.

* **[2023 - Impact of IOTLB](https://peerj.com/articles/cs-1385/)** "Overcoming the IOTLB wall for multi-100-Gbps Linux-based networking" looks at the impact of the IOTLB using FastClick.

* **[2022 - The Benefits of General-Purpose On-NIC Memory](https://dl.acm.org/doi/10.1145/3503222.3507711)** is a paper published at ASPLOS'22 using FastClick as prototype to show how much using NIC memory can improve performance.

* **[2022 - Gallium](https://dl.acm.org/doi/pdf/10.1145/3387514.3405869)** analyses a Click pipeline to run some parts on a P4 switch. Gallium saves 21-79% of processing cycles and reduces latency by about 31% across various software middleboxes.

* **[2022 - Packet Order Matters](https://www.usenix.org/conference/nsdi22/presentation/ghasemirahni)** uses FastClick to reorder packets in a small us-scale window, allowing to increase temporal and spatial locality and increase server efficiency.

* **[2022 - Morpheus](https://dl.acm.org/doi/abs/10.1145/3503222.3507769)** applies run-time optimizations to FastClick to avoid trampolines and streamline the binary for heavy hitters.

* **[2021 - Inference of virtual network functions’ state via analysis of the CPU behavior](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9625619)** is fingerprinting FastClick's memory access (among others) to infer NF state.

* **[2021 - IAT](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9499850)** IAT dynamically chooses the tenants that share its LLC resource with DDIO to minimize the performance interference by both the tenants and the I/O. It is demonstrated using FastClick and Redis.

* **[2021 - PacketMill](https://packetmill.io/)** is presented at ASPLOS'21. It boosts the performance of network packet processing frameworks by melting the driver and the pipeline together.

* **[2021 - ConnTrack](https://ieeexplore.ieee.org/abstract/document/9481841)** uses FastClick as the prototype to compare many hash-tables implementations in a connection tracking environment. The results of that paper are still to be integrated in FastClick.

* **[2020 - CrossRSS](https://www.tombarbette.be/crossrss/)** uses FastClick for its simulations.

* **[2020 - ddio-bench](https://github.com/aliireza/ddio-bench)** uses FastClick and Metron to measure the performance Data Direct I/O (DDIO) technology in different scenarios. The [paper](https://www.usenix.org/conference/atc20/presentation/farshin).

* **[2020 - Cheetah](https://github.com/cheetahlb/)** is a load-balancer presented at NSDI'20. Cheetah is a new load balancer that solves the challenge of remembering which connection was sent to which server without the traditional trade off between uniform load balancing and efficiency. Cheetah is up to 5 times faster than stateful load balancers and can support advanced balancing mechanisms that reduce the flow completion time by a factor of 2 to 3x without breaking connections, even while adding and removing servers.

* **2019 - RSS++** performs load and state-aware intra-server load-balancing. [RSS++](https://github.com/rsspp) works by _tweaking NICs' RSS indirection tables_. To do so, RSS++ monitors the load of each RSS bucket and solves an optimization problem to re-assign RSS buckets to different CPU cores. Moreover, RSS++ proposes a state migration algorithm to avoid synchronization problems when rebalancing. RSS++ can load-balance either FastClick applications or _any socket application_ by attaching to XDP using BPF code and ethtool to change the indirection table. This is NOT Click in Kernel mode, it only uses standard APIs to communicate with the Kernel.
In our [ACM CoNEXT 2019 paper](https://conferences2.sigcomm.org/co-next/2019/#!/program) we demonstrated how  RSS++ evenly balances 100 Gbps of iperf traffic across 12 CPU cores of an 18-core server, while a regular RSS-based iperf server requires the entire processing capacity (i.e., 18 cores). RSS++ not only saves 6 CPU cores (a third of the server's capacity) but also dramatically reduces the tail latency of the iperf server by 4.5x. Find more exciting results in our [paper](http://kth.diva-portal.org/smash/get/diva2:1371780/FULLTEXT01.pdf).

* **[2018 - MiddleClick](https://www.diva-portal.org/smash/get/diva2:1582880/FULLTEXT01.pdf)** is now merged into FastClick and focuses on providing efficient flow-based service chaining. It was published in [2021 - ToN](https://dl.acm.org/doi/abs/10.1109/TNET.2021.3099240)in 2021 after[an invited paper](https://www.tombarbette.be/wp-content/uploads/2018/10/barbette.pdf)in 2018.

* **[2018 - Beamer](https://github.com/beamer-lb/)** is using FastClick for its high-speed stateless load-balancer dataplane implementation. The [paper](http://nets.cs.pub.ro/~costin/files/beamer.pdf).

* **2018 - Metron** is another FastClick branch that combines a DPDK-based FastClick agent with a [controller](https://github.com/gkatsikas/onos/tree/metron-ctrl-1.14.0), based on [ONOS](https://onosproject.org/) and the [ONOS server device drivers](https://wiki.onosproject.org/display/ONOS/Server+Device+Driver+Tutorial). Metron (i) offloads service chains' classification operations into programmable hardware (i.e., OpenFlow switches and/or server network cards) and (ii) performs accurate packet dispatching (using tags) to _eliminate_ _inter-core communication_. Metron achieves ultra efficient packet processing at the speed of the underlying hardware. 
In our [USENIX NSDI 2018 paper](https://www.usenix.org/conference/nsdi18/presentation/katsikas) we demonstrated how Metron realizes deep packet inspection at 40 Gbps (on top of an OpenFlow switch and 4x10 GbE Intel NICs) and stateful service chains at the speed of a 100 GbE Mellanox ConnectX-4 NIC. A [follow-up paper](https://dl.acm.org/doi/10.1145/3465628) was published in ACM ToCS in 2021 including support for scaling blackboxes.

* **[2016 - SplitBox](https://dl.acm.org/doi/abs/10.1145/2940147.2940150)** uses FastClick for its privacy-preserving firewall dataplane.

## Academic work using FastClick only as a point of comparison
Contrary to the previous section, these papers only run FastClick as a point of comparison.

* **[2018 - Comparing the performance of state-of-the-art software switches for NFV](https://www.researchgate.net/profile/Tianzhu_Zhang6/publication/337775257_Comparing_the_performance_of_state-of-the-art_software_switches_for_NFV/links/5dec0f4f299bf10bc3495146/Comparing-the-performance-of-state-of-the-art-software-switches-for-NFV.pdf)** compares FastClick with others frameworks such as VPP and BESS. VPP shows generally lower performance. BESS is generally performing faster, but also has less features. This difference is now compensated by PacketMill's improvement.

* [OpenPATH](https://www.sciencedirect.com/science/article/pii/S1084804521002022?via%3Dihub) is a service chaining framework that analyses dependencies between NF to enable parallelism. It compares with VPP, BESS and FastClick and performs better as it uses a different I/O virtualization mechanism, likely orthogonal to the performance of NFs themselves.

* [mmb](https://arxiv.org/pdf/1904.11277.pdf) is an arxiv paper which compares to FastClick here and there as part of the evaluation of their technique to build a stateless and stateful matching algorithm. Forwarding performance are similar. The firewall is performing worst because of the algorithm used in Click is an LPM as stated in 4.3.2 and authors actually use a 5-tuple match which is a very different, much more limited kind of matching. Recent work on FlowIPManager+FlowIPNAT enables "thread-safe" and much more efficient multi-threading than IPRewriter. Though, using per-thread NAT is still a better approach, allowed by recent NICs as they can ensure returning packets go on the right core (symmetric 2-tuple RSS or port range classification).


## As a packet generator

Somehow deserve its own category. The wiki contains information about advanced use case to build a fit-for-purpose packet generator.

 * **[2020 - Letting off STEAM: Distributed Runtime Traffic Scheduling for Service Function Chaining](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9155404&casa_token=ImKEgz3ESYEAAAAA:O973--hRhsE9h-9Bsu-V6BFpk1vR4Vqzhfm6bjhg2c6ckpZuDMbWyGOG1OnWP6tT3j9VCYocdOc2&tag=1)**

## Complete citation list
The complete publication list mentioning FastClick can be found at [google scholar's FastClick citations](https://scholar.google.be/scholar?cites=7779603294942528195)

## Companies using (Fast)Click

There are at least 3 companies using Click internally, sometimes with some bits of FastClick, but none specifically state it officially. It's more than probable more companies use it...
