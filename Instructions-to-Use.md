# Using Smooth Start

SmoothStart has been implemented as a child class of TcpNewReno, with the slow start algorithm replaced by smooth start.

1. Clone the ns-3-Smooth-Start repository.
2. Switch to the branch 'smooth-start-second-track'.
3. Run './waf configure --enable-tests --enable-examples'
4. Run './waf' to build. This will take some time.
5. Copy './examples/tcp/tcp-variants-comparison.cc' into the './scratch' directory.
6. Change the 'pcap' and 'flow_monitor' variable to true.
7. Run './waf' to build it.
8. Run './waf --run scratch/tcp-variants-comparison' to run the program
9. .pcap and .flowmonitor files will be created. .flowmonitor file has an XML format, and contains flow details from which throughput and percentage packets dropped can be calculated.
10. Value of the variable 'transport_prot' can be changed to "SmoothStart" and built and run again.

