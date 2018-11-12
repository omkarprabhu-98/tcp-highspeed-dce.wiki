## Lookup tables in ns-3 implementation of TCP HighSpeed
* TableLookupA: The mapping gives **cwnd** value.
* TableLookupB: The mapping gives **md** value for a window (unlike Linux implementation md<<8 isn't stored in ns-3).
## Functions in ns-3 implementation of TCP HighSpeed
### Congestion Avoidance
The purpose of this function is to implement `cwnd = cwnd + a(w)/cwnd`
```cpp
 void
 TcpHighSpeed::CongestionAvoidance (Ptr<TcpSocketState> tcb, uint32_t segmentsAcked)
 {
   NS_LOG_FUNCTION (this << tcb << segmentsAcked);
 
   uint32_t segCwnd = tcb->GetCwndInSegments ();
   uint32_t oldCwnd = segCwnd;
 
   if (segmentsAcked > 0)
     {
       uint32_t coeffA = TableLookupA (segCwnd);
       m_ackCnt += segmentsAcked * coeffA;
     }
 
   while (m_ackCnt >= segCwnd)
     {
       m_ackCnt -= segCwnd;
       segCwnd += 1;
     }
 
   if (segCwnd != oldCwnd)
     {
       tcb->m_cWnd = segCwnd * tcb->m_segmentSize;
       NS_LOG_INFO ("In CongAvoid, updated to cwnd " << tcb->m_cWnd <<
                    " ssthresh " << tcb->m_ssThresh);
     }
 }

```
### Get ssthresh
This function is used to reduce the congestion window size by b(w) whenever a packet loss is encountered. 
Essentially, the following action is carried out by this function.
`cwnd = (1-b(w))*cwnd` 
```cpp
 uint32_t
 TcpHighSpeed::GetSsThresh (Ptr<const TcpSocketState> tcb,
                            uint32_t bytesInFlight)
 {
   NS_LOG_FUNCTION (this << tcb << bytesInFlight);
 
   uint32_t segCwnd = bytesInFlight / tcb->m_segmentSize;
 
   double b = 1.0 - TableLookupB (segCwnd);
   uint32_t ssThresh = static_cast<uint32_t> (std::max (2.0, segCwnd * b));
 
   NS_LOG_DEBUG ("Calculated b(w) = " << b <<
                 " resulting (in segment) ssThresh=" << ssThresh);
 
   return ssThresh * tcb->m_segmentSize;
 }
```