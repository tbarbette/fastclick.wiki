# Use the right image for performance

DPDK and FastClick both target high performance, therefore compiling with the right architecture is important to take advantage of AVX and latest instructions. You should therefore use the right image builded for the latest architecture, or build it yourself.

In short, use the image `fastclick-dpdk-$(gcc -march=native -E -v - </dev/null 2>&1 | grep cc1)`

# Building the docker image  

There are currently 2 args:
 * machine : Target architecture, see above. It is "default" which is the lowest DPDK supports (something with SSE 4.2).
 * source : if "1" keep the source of DPDK and FastClick in the container, default 0     
                                                                                                                                                       ```
docker build machine=native source=0 -t fastclick-dpdk .
```
