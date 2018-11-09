### Modifying TCP response Function

Standard TCP has a response function , that is defined as follows 

`w = 1.2/sqrt(p)` 

A direct implication that we get from this function is that standard TCP follows an AIMD approach or additive increase multiplicative decrease approach. Whenever standard TCP enters the congestion avoidance phase for every ACK that it receives the congestion window increases by one(assuming 1- RTT for the same).Moreover, if a packet loss happens in this stage congestion windows is intialized to 1 and ssthresh value set to cwnd/2. 

**Problem**

In the slow start phase assuming that a large congestion window size has reached and then a packet loss occurs then ssthresh=cwnd/2. Now once cwnd reaches ssthresh value by a multiplicative increase then the algorithm shifts to the congestion avoidance phase. Here, the congestion window increase by only one for after ACKS for all the send packets in 1-RTT is received. This is poor as in this case standard TCP fails to utilize the available bandwidth. It can be possible that there exists ample available bandwidth in the network and still TCP increases the cwnd very gradually. 

**Solution**

Highspeed TCP highlights this drawback of standard TCP and proposes to use the available bandwidth more quickly for larger congestion window sizes and very less packet loss rate. It is justified in its behaviour in terms of fairness as it is only utilizing the available bandwidth which standard TCP fails to utilize. It does not hamper of restrict standard TCP from utilizing the available bandwidth. 

Moreover, Highspeed-TCP also ensures that if packet loss rate is high (highly congested network) it behaves like standard TCP to ensure fairness, as now both the protocols are trying to obtain the available bandwidth simultaneously which was not the case for lesser number of packet loss rates. 

To specify a modified response function for HighSpeed TCP, three parameters are use namely

* Low_Window
* High_Window
* High_P

If the current congestion window is at most Low_Window in size then highspeed TCP response function is same as the standard TCP's response function.

Else, a new response function is defined as follows

`w = 0.12/p^0.835`