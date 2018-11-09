### Introduction

The HighSpeed TCP which is a modification to TCP's congestion control mechanism and it's proposed for TCP connections that deal with large congestion windows sizes.

* The average congestion window for Standard TCP is approximately 1.2/sqrt(p) where p stands for the packet loss rate.

* However,this estimation is quite unrealistic as it does not meet the requirements of current networks. This is due to the fact that such an estimation of the congestion window expects a bit error of 2*10^(-14)(hence avoiding re-transmissions and thus increased congestion).

  


