The Response function for TCP HighSpeed has to be translated into additive increase and multiplicative decrease parameters. The HighSpeed response cannot be achieved by TCP with an additive increase of one segment per round trip time and a multiplicative decrease of halving the current congestion window. HighSpeed is most likely to achieve an acceptable compromise between moderate increases and timely decreases by modifying both the increase and the decrease parameter.

Let,
- congestion window increase by a(w) segments per round-trip time in the absence of congestion
- congestion window decrease to w*(1 - b(w)) segments in response to a round trip time with one or more loss events

Thus,
In response to a single acknowledgement, HighSpeed TCP increases its congestion window as follows

`w <- w + a(w)/w`

In responsne to a congestion acknowledgement, HighSpeed TCP decreases its congestion window as follows

`w <- w*(1 - b(w))`

* For w <= Low_Window
For a Standard TCP a(w) = 1 and b(w) = 1/2. HighSpeed TCP uses the same values of a(w) and b(w) for w <= Low_Window 

* For w 


Look Up tables for increase and decrease parameters a(w) and b(w) for HighSpeed TCP are given in Page 30 of the RFC, for the default values of Low_Window  = 38, High_Window = 83000, High_P = 10^-7, and High_Decrease = 0.1