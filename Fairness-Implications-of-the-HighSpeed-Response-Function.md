The aim is to infer the fairness between flows of Standard and HighSpeed TCP using the two responses functions.

Consider the following variables
- P: Packet drop rate
- W_Standard: Average Congestion Window for Standard TCP
- W_HighSpeed: Average Congestion Window for Standard TCP

Here a single HighSpeed TCP connection is receiving **W_HighSpeed/W_Standard** time the throughput of a single Standard TCP connection competing in the same environment.

Given 100ms round trip time, 1500 byte packet we get the following data
Aggregate window gives the aggregate congestion window of the two competing TCP connections

Packet Drop Rate P | Fairness | Aggregate Window | Bandwidth
-----|------ | -----|------ | 
 10^-2 | 1.0 | 24 | 2.8 Mbps
 10^-3 | 1.0 | 76 | 9.1 Mbps
 10^-4 | 2.2 | 383 | 45.9 Mbps
 10^-5 | 4.7 | 2174 | 260.8 Mbps
 10^-6 | 10.2 | 13479 | 1.6 Gbps
 10^-7 | 22.1 | 87776 | 10.5 Gbps

**Fairness** here corresponds to the throughput TCP Highspeed flow reveives relative to Standard TCP in the same environment using the same pipe. Due to the different response functions W_HighSpeed will be higher than W_Standard. With packet loss rates of 10^-6 the unfairness is more severe and we enter a state where a Standard TCP connection requires at most one congestion event every 800 RTT's (RTT's between losses: 2/3 * W) in order to make use of the available bandwidth.

Justification: There are not a lot of TCP connnections effectively operating in this state today, with benefits of the HighSpeed response funtions would outweight the unfairness that would be experienced by Standard TCP in this state. 
The parameter **Low_Window** determines the point of divergence between Standard and HighSpeed Response Functions

#### Check the time it takes a standard or HighSpeed TCP flow to converge to fairness against a pre-existing TCP flow. 
- Worst case when a new flow is starting up, completing against a high bandwidth existing flow, and the new flow suffers a packet loss and exists slow start while its window is still small. eg. A new flow has entered congestion avoidance phase when its congestion window is only 1 packet. Now a standard TCP flow will increase its window by at most one packet per round-trip time, and after N round-trip times has only achieved a window of N packets. In constrast, a HighSpeed flow increases much faster than a standard TCP flow while in the congestion avaiodance phase and we can reach fairness much faster.

RTT | HS_Window | Standard_TCP_Window
 --- | --------- | -------------------
 100 | 131 | 100
 200 | 475 | 200
 300 | 1131 | 300
 400 | 2160 | 400
 500 | 3601 | 500
 600 | 5477 | 600
 700 | 7799 | 700
 800 | 10567 | 800
 900 | 13774 | 900
 1000 | 17409 | 1000
 1100 | 21455 | 1100
 1200 | 25893 | 1200
 1300 | 30701 | 1300
 1400 | 35856 | 1400
 1500 | 41336 | 1500
 1600 | 47115 | 1600
 1700 | 53170 | 1700
 1800 | 59477 | 1800
 1900 | 66013 | 1900
 2000 | 72754 | 2000

Table: The congestion window during congestion avoidance phase (starting with a congestion window of 1 packet during RTT 1).


