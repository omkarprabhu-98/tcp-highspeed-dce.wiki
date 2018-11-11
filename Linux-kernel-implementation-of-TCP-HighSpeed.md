### A Brief Introduction On TCP Congestion Control Implementation in Linux

In Linux TCP congestion control is implemented in the network stack of the kernel providing five congestion states.

* **TCP_CA_OPEN**
A connection is in this state if no congestion is sensed.

* **TCP_CA_CWR** When local congestion is signaled by the network interface device driver or congestion feedback is received based on ECN signaling, TCP_CA_CWR is entered.

* **TCP_CA_Disorder** When the first duplicated ACK is received, TCP_CA_Disorder is entered.If the next ACK acknowledges new data, TCP_CA_Disorder is left and we go back to TCP_CA_Open.

* **TCP_CA_Recovery** Else if a second duplicated ACK is received, TCP_CA_Recover y is entered. When entering recovery state, a new Slow Start threshold ssthresh is requested from the congestion control algorithm. During recovery the congestion window is (step-wise) reduced to ssthresh.

* **TCP_CA_LOSS** The TCP_CA_Loss state is entered when congestion is detected due to an RTO. In this case all data in flight are assumed to be lost and the congestion window is reset to a minimum value.
 
 





```javascript {.line-numbers}
function add(x, y) {
  return x + y
}
```