**FastClick** is an ever evolving project since the original [ANCS paper](https://orbi.uliege.be/handle/2268/181954). For example, the research package contains ongoing work on multi-threading elements while the [github projects page](https://github.com/tbarbette/fastclick/projects) contains ideas for future improvements.

## Academic
* **[MiddleClick](https://orbi.uliege.be/handle/2268/223111)** is available as a FastClick branch and focuses on providing efficient flow-based service chaining. 

* **[Beamer](https://github.com/beamer-lb/)** is using FastClick for its high-speed stateless load-balancer dataplane implementation.

* **Metron** is another FastClick branch that combines a DPDK-based FastClick agent with a [controller](https://github.com/gkatsikas/onos/tree/metron-ctrl-1.14.0), based on [ONOS](https://onosproject.org/) and the [ONOS server device drivers](https://wiki.onosproject.org/display/ONOS/Server+Device+Driver+Tutorial). Metron (i) offloads service chains' classification operations into programmable hardware (i.e., OpenFlow switches and/or server network cards) and (ii) performs accurate packet dispatching (using tags) to _eliminate_ _inter-core communication_. Metron achieves ultra efficient packet processing at the speed of the underlying hardware. 
In our [USENIX NSDI 2018 paper](https://www.usenix.org/conference/nsdi18/presentation/katsikas) we demonstrated how Metron realizes deep packet inspection at 40 Gbps (on top of an OpenFlow switch and 4x10 GbE Intel NICs) and stateful service chains at the speed of a 100 GbE Mellanox ConnectX-4 NIC.

* **[SplitBox](https://dl.acm.org/doi/abs/10.1145/2940147.2940150)** uses FastClick for its privacy-preserving firewall dataplane.

* **RSS++** is a Metron branch that performs load and state-aware intra-server load-balancing. [RSS++](https://github.com/rsspp) works by _tweaking NICs' RSS indirection tables_. To do so, RSS++ monitors the load of each RSS bucket and solves an optimization problem to re-assign RSS buckets to different CPU cores. Moreover, RSS++ proposes a state migration algorithm to avoid synchronization problems when rebalancing. RSS++ can load-balance either FastClick applications or _any socket application_ by attaching to XDP using BPF code and ethtool to change the indirection table. This is NOT Click in Kernel mode, it only uses standard APIs to communicate with the Kernel.
In our [ACM CoNEXT 2019 paper](https://conferences2.sigcomm.org/co-next/2019/#!/program) we demonstrated how  RSS++ evenly balances 100 Gbps of iperf traffic across 12 CPU cores of an 18-core server, while a regular RSS-based iperf server requires the entire processing capacity (i.e., 18 cores). RSS++ not only saves 6 CPU cores (a third of the server's capacity) but also dramatically reduces the tail latency of the iperf server by 4.5x. Find more exciting results in our [paper](http://kth.diva-portal.org/smash/get/diva2:1371780/FULLTEXT01.pdf).

* **[Cheetah](https://github.com/cheetahlb/)** is a load-balancer accepted to appear at NSDI'20, stay tuned for more.
