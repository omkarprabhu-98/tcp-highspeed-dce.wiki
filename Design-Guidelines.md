### Design Guidelines

Motivation for proposing TCP-highspeed comes from the following
* Achieve high per-connection throughput maintaining realistic packet loss rates.
* Reach high throughput reasonably quickly when in slow-start.
* When multiple timeouts are encountered, still reach high throughput without very large delays.
* Do not rely on routers for feedback or support to control congestion (like a black box approach).
* Perform at least as well as standard TCP in environments with moderate or high congestion(where congestion window size is not very large at the moment).

**How does users achieve achieve high throughput?**

Usually multiple parallel TCP connections are opened for this reason.

**Problem**

This situation is not fair to other TCP users and is more aggressive as the value of n where n stands for number of parallel TCP connection opened is completely under the user's control.

**Solution**

TCP-highspeed protocol aims to 
* Avoid the above mentioned unfairness.
* Use the available bandwidth more effectively.

### Non Goals

* To be TCP compatible(fair) in environments with very low packet drop rates. This is not a goal of the algorithm as standard TCP does not effectively utilize the available bandwidth when the packet loss rate is very low, so in such scenarios there is no harm in TCP high speed being aggressive in it's approach.

* Ramping up more quickly than allowed by slow-start. The founders of the proposed algorithm believe that such a measure would lead to necessitating more explicit feedback from the routers along the path. 

* Avoiding oscillations in environments with only one-way long-lived flows all with the same round-trip times.







