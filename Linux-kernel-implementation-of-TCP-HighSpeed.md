### A Brief Introduction On TCP Congestion Control Implementation in Linux

In Linux TCP congestion control is implemented in the network stack of the kernel providing five congestion states.

* **TCP_CA_OPEN**
A connection is in this state if no congestion is sensed.

* **TCP_CA_CWR** When local congestion is signaled by the network interface device driver or congestion feedback is received based on ECN signaling, TCP_CA_CWR is entered.

* **TCP_CA_Disorder** When the first duplicated ACK is received, TCP_CA_Disorder is entered.If the next ACK acknowledges new data, TCP_CA_Disorder is left and we go back to TCP_CA_Open.

* **TCP_CA_Recovery** Else if a second duplicated ACK is received, TCP_CA_Recover y is entered. When entering recovery state, a new Slow Start threshold ssthresh is requested from the congestion control algorithm. During recovery the congestion window is (step-wise) reduced to ssthresh.

* **TCP_CA_LOSS** The TCP_CA_Loss state is entered when congestion is detected due to an RTO. In this case all data in flight are assumed to be lost and the congestion window is reset to a minimum value.

We can implement our own custom congestion control schemes as part of the kernel code. This is then dynamically loaded during the run time with a need for a restart.

A structure is defined in the Linux kernel module to implement congestion control algorithms using this structure as plug-able modules. The structure is defined in the `/include/net/tcp.h` file.

### Definition of the congestion control structure

```c {.line-numbers}
struct tcp_congestion_ops {
	struct list_head list;
	void (*init)(struct sock *sk);
	void (*release)(struct sock *sk);
	u32 (*ssthresh)(struct sock *sk);
	u32 (*min_cwnd)(struct sock *sk);
	void (*cong_avoid)(struct sock *sk, u32 ack,
					     u32 rtt, u32 in_flight, int good_ack);
	void (*rtt_sample)(struct sock *sk, u32 usrtt);
	void (*set_state)(struct sock *sk, u8 newstate);
	void (*cwnd_event)(struct sock *sk, enum tcp_ca_event ev);
	u32 (*undo_cwnd)(struct sock *sk);
	void (*pkts_acked)(struct sock *sk, u32 num_acked);
	void (*get_info)(struct sock *sk, u32 ext, struct sk_buff *skb);
	char name[TCP_CA_NAME_MAX];
	struct module *owner;
};
```

* **init()** Its called when a new socket is created and the connection was successfully
established after TCP’s 3-way handshake. It can also be called when the connection was idle for a long time.

* **release()** It is called before a socket is closed to, e.g, release any memory that was allocated beyond the reserved congestion control space.

* **ssthresh()** It is called once when a congestion state is entered. This method is mandatory and implements the decrease behavior.

* **min_cwnd()** It is called to request the minimal allowed congestion window.

* **set_state()** It is called before any congestion state is changed.

* **cong_avoid()** is called for each ACK in a non-congestion state.This method is mandatory and implements the increase behavior. 

* **cwnd_event()** It is called when any of the following congestion events occur. The input parameter ev can be used to denote which event has happened.

* **undo_cwnd()** It is called when the congestion window was reduced previously due to wrong congestion detection based on a transient situation,e.g. reodering. A larger con-gestion window should be returned to restore the situation before the window reduction.

* **pkts_acked()** It is called for each ACK that is received.


The following section describes the TCP highspeed implementation of the Linux kernel

```c {.linenumbers}
static const struct hstcp_aimd_val {
	unsigned int cwnd;
	unsigned int md;
} hstcp_aimd_vals[] = {
	{     38,  128, /*  0.50 */ },
	{    118,  112, /*  0.44 */ },
	{    221,  104, /*  0.41 */ },
        --------The remaining--------

```
The structure hstcp_aimd_val is defined to store two values namely
* **cwnd:** This stands for the congestion windows column in the lookup table A for highspeed TCP
* **md:**   This stores the value b in an indirect form such that current cwnd*md << 8 will give the corresponding 
        look up table A value for b(w) corresponding to a the above cwnd.

```c {.linenumbers}
struct hstcp {
	u32 ai;
};

```
The above structure is used to store the a(w) value that will be later used as a parameter to increase congestion window size in high speed tcp during congestion avoidance phase.

```c {.linenumbers}
static void hstcp_init(struct sock *sk)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct hstcp *ca = inet_csk_ca(sk);

	ca->ai = 0;

	/* Ensure the MD arithmetic works.  This is somewhat pedantic,
	 * since I don't think we will see a cwnd this large. :) */
	tp->snd_cwnd_clamp = min_t(u32, tp->snd_cwnd_clamp, 0xffffffff/128);
}
```

The above function is called after a tcp connection is established after a 3 way handshake.

* `tp` is a variable defined with type structure type tcp_sock. It is assigned a pointer of tcp_sk(Tcp socket) type.
* `ca` is another pointer which points to the fixed amount of space that assigned to the socket variable passed to it to maintain congestion control state of the current tcp connection. Here we store the variable ai of the structure as another congestion control parameter in this space for future use to increase congestion window size size in the congestion avoidance phase.

* `tp->snd_cwnd_clamp` stores information about the maximum possible congestion window size during the execution of the congestion control algorithm.

``` c {.linenumbers}
static void hstcp_cong_avoid(struct sock *sk, u32 ack, u32 acked)
{
	struct tcp_sock *tp = tcp_sk(sk);
	struct hstcp *ca = inet_csk_ca(sk);

	if (!tcp_is_cwnd_limited(sk))
		return;

	if (tcp_in_slow_start(tp))
		tcp_slow_start(tp, acked);
	else {
		/* Update AIMD parameters.
		 *
		 * We want to guarantee that:
		 *     hstcp_aimd_vals[ca->ai-1].cwnd <
		 *     snd_cwnd <=
		 *     hstcp_aimd_vals[ca->ai].cwnd
		 */
		if (tp->snd_cwnd > hstcp_aimd_vals[ca->ai].cwnd) {
			while (tp->snd_cwnd > hstcp_aimd_vals[ca->ai].cwnd &&
			       ca->ai < HSTCP_AIMD_MAX - 1)
				ca->ai++;
		} else if (ca->ai && tp->snd_cwnd <= hstcp_aimd_vals[ca->ai-1].cwnd) {
			while (ca->ai && tp->snd_cwnd <= hstcp_aimd_vals[ca->ai-1].cwnd)
				ca->ai--;
		}

		/* Do additive increase */
		if (tp->snd_cwnd < tp->snd_cwnd_clamp) {
			/* cwnd = cwnd + a(w) / cwnd */
			tp->snd_cwnd_cnt += ca->ai + 1;
			if (tp->snd_cwnd_cnt >= tp->snd_cwnd) {
				tp->snd_cwnd_cnt -= tp->snd_cwnd;
				tp->snd_cwnd++;
			}
		}
	}
}
```

* `tcp_in_slow_start(tp)` returns true if finite state machine executing congestion control is currently in the slow start phase.
* if not in slow start then the congestion avoidance code is executed. Here the AIMD parameters are modified. 

*  The code under `if (tp->snd_cwnd>hstcp_aimd_vals[ca->ai].cwnd)` is used to check, above which row in the look up table A, the current congestion window size lies. `hstcp_aimd_vals` stores the lookup table.
For each entry in the table traversed the ai value is increased by one which corresponds to the a(cwnd) value corresponding to the current congestion window. The condition `ac->ai<HSTCP_AIMD_MAX-1` is used to prevent the iterator from crossing the maximum size of the look up table A. `HSTCP_AIMD_MAX` is defined in the linux code as the size of the look up table A.

*  Similarly, The code under `if (tp->snd_cwnd<=hstcp_aimd_vals[ca->ai].cwnd)` is used to ensure that `hstcp_aimd_vals[ca->ai-1].cwnd <snd_cwnd <=hstcp_aimd_vals[ca->ai].cwnd`.

* **It is important to note here that ca->ai value is incremented under a while loop under each of these for loops.The while loop is run until an entry that is just greater than or equal to the current congestion window size is found in the look up table A. The corresponding a(w) value will be of significance as explained subsequently.**
 
* The code under the next if condition does an additive increase to the current congestion window if its permitted(i.e the current congestion window size is lesser than the maximum allowed congestion window size `tp->snd_cwnd_clamp`).To implement `cwnd = cwnd + a(w)/cwnd`, the methadology used by the program is as follows.
tp->snd_cwnd_cnt is a congestion control state variable that stores the fraction of the cwnd by which, for each ACK recieved in congestion avoidance phase, the cwnd should be increased. Let us take a small example. Say the congestion window size=4, and the a(w) value is 2 for this congestion window. Hence, the congestion window should increase by 2/4 after each ACK. This is equivalent to saying that after 2 ACK's and not 4 ACK's(standard TCP) the congestion window increases by one. Hence after 4 ACKS the congestion window increases by 4*(2/4) amount which is 2.This is what is desired. The same analogy is implemented in the linux code. Whenever an ACK is received the congestion avoidance function is triggered. This function then computes the a(w) for the current congestion window. After this computation, under the additive increase if loop the snd_cwnd_cnt is increased by a(w)(in our example above a(w) was 2). This variable continues to be incremented in multiples of a(w) till it equals the congestion window size. At this point the if condition below is executed
```c {.linenumbers}
if (tp->snd_cwnd_cnt >= tp->snd_cwnd) {
	tp->snd_cwnd_cnt -= tp->snd_cwnd;
	tp->snd_cwnd++;
}
```
What this code does essentially is to increase the cnd_cwnd by one at this point.Note that this point is earlier than the case where we wait for all the ACKS to arrive as snd_cwnd_cnt is increased in multiples of a(w) and not 1.
Moreover, the tp->snd_cwnd_cnt is decreased by the current congestion window size as an increment of cwnd has been performed already.



```c {.linenumbers}
static u32 hstcp_ssthresh(struct sock *sk)
{
	const struct tcp_sock *tp = tcp_sk(sk);
	const struct hstcp *ca = inet_csk_ca(sk);

	/* Do multiplicative decrease */
	return max(tp->snd_cwnd - ((tp->snd_cwnd * hstcp_aimd_vals[ca->ai].md) >> 8), 2U);
}
```

* The above snippet is used to reduce the congestion window size by b(w) whenever a packet loss is encountered. ie, `cwnd=(1-b(w))*cwnd`.hstcp_aimd_vals[ca->ai].md returns the value corresponding to the current row chosen for the congestion window. Then a bit wise right shift operation is done to extract b(w) and perform the decrease in congestion window.

 


