### Problem Description

The following table summarizes the RTT's between Congestion Events for the Standard TCP,for 1500-Byte Packets and a Round-Trip Time of 0.1 Seconds.

TCP Throughput (Mbps)| RTTs Between Losses| W |P
-------------------- |------------------- | - |-----|
1  | 5.5  |  8.3   | 0.02
10  |                 55.5   |         83.3 |   0.0002
100  |                555.5   |        833.3  |  0.000002
1000  |               5555.5   |       8333.3  |  0.00000002
10000   |             55555.5    |     83333.3   | 0.0000000002

* Average Throughput             =  B bps
* Packet size                    =  D bytes(1500)
* Round Trip Time                =  R seconds(0.1)
* The average congestion windows =  W
* Drop Rate                      =  P 

By statistics an average TCP throughput of B bps requires a loss event at most every B*R/(12D) round -trip times.

* As can be observed at a steady packet drop rate of 1.5/w^2 with the increase in Windows size higher throughput is obtained.

* The proposed algorithm proposes to give a minimal modification to TCP's increase and decrease parameters, for TCP connections with larger windows.








