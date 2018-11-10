The Response function for TCP HighSpeed has to be translated into additive increase and multiplicative decrease parameters. The HighSpeed response cannot be achieved by TCP with an additive increase of one segment per round trip time and a multiplicative decrease of halving the current congestion window. HighSpeed is most likely to achieve an acceptable compromise between moderate increases and timely decreases by modifying both the increase and the decrease parameter.

Let,
- congestion window increase by a(w) segments per round-trip time in the absence of congestion
- congestion window decrease to w*(1 - b(w)) segments in response to a round trip time with one or more loss events

Thus,
In response to a single acknowledgement, HighSpeed TCP increases its congestion window as follows

`w <- w + a(w)/w`

In responsne to a congestion acknowledgement, HighSpeed TCP decreases its congestion window as follows

`w <- w*(1 - b(w))`

#### For w <= Low_Window
For a Standard TCP a(w) = 1 and b(w) = 1/2. HighSpeed TCP uses the same values of a(w) and b(w) for w <= Low_Window 

#### For w = High_Window the corresponding loss rate of High_P, the following is obtained

`a(w) = High_Window^2 * High_P * 2 * b(w) / (2 - b(w))` - (2)

We use the parameter High_Decrease to specify b(w) for w = High_Window and use Equationn (2) to derive the increase paramter a(w) for w = High_Window. Along with High_P = 10^-7 and High Window = 83000

eg. we specify High_Decrease = 0.1 by stating b(83000) = 0.1 impliing that the congestion window would decrease by 10% after a congestion event. Then equation 2 gives a(83000) = 72 for a increase of 72 segments or just under 0.1% within a RTT for w = 83000

#### For w > Low_Window and w < High_Window
We let b(w) vary linearly as the log of w:

`b(w) = (High_Decrease - 0.5) (log(w) - log(W)) / (log(W_1) - log(W)) + 0.5`

for W = Low_Window and W_1 = High_WIndow.

Now a(w) -> increase parameter can be calculated as follows:

`a(w) = w^2 * p(w) * 2 * b(w) / (2-b(w))`

For p(w) -> packet drop rate for congestion window w and we have
`p(w) = 0.078/w^1.2`

Look Up tables for increase and decrease parameters a(w) and b(w) for HighSpeed TCP are given in Page 30 of the RFC, for the default values of Low_Window  = 38, High_Window = 83000, High_P = 10^-7, and High_Decrease = 0.1