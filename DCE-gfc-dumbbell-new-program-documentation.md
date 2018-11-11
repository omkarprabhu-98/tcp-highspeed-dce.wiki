### Functions Used

- Used to check queue value every 0.001 during the simulation and value save in `queue-size.plotme` file
    ```cpp
    void
    CheckQueueSize (Ptr<QueueDisc> queue)
    ```

- ns-3: Detect change in congestion window and store value in `cwndTraces/A.plotme` file
    ```cpp
    static void
    CwndChangeA/B/C/D/E (uint32_t oldCwnd, uint32_t newCwnd) 
    ```
- Receive and consume traffic generated to an IP address and port.

    ns-3
    ```cpp
    void InstallPacketSink (Ptr<Node> node, uint16_t port)
    ```
    linux
    ```cpp
    void InstallPacketSink (Ptr<Node> node, uint16_t port, std::string sock_factory)
    ```

- Send as much traffic as possible, trying to fill the bandwidth.

    ns-3
    ```cpp
    void InstallBulkSend (Ptr<Node> node, Ipv4Address address, uint16_t port, 
                      uint32_t nodeId, uint32_t cwndWindow,
                      Callback <void, uint32_t, uint32_t> CwndTrace)
    ```
    linux
    ```cpp
    void InstallBulkSend (Ptr<Node> node, Ipv4Address address, uint16_t port, std::string sock_factory)

    ```

- Run the ss command for the process running Linux stack
    ```cpp
    static void GetSSStats (Ptr<Node> node, Time at, std::string stack)
    ```

### Main function
Brief Overview

1. Initially all variables pertaining to protocol, queue management algorithm, data  packet size, etc. are defined
2. Configurations are set for ns-3 environment
3. The dumbbell topology is created with 5 nodes each of left of one and right of another router
    (5) -- (1) -- (1) -- (5)
4. Point to point connections (i.e. router to router and router to leafs/nodes) between nodes are set up as shown above. Also for each connection, delay and data rate is set.
5. Installation of linux/ns3 stacks on nodes and routers depending on which environment is currently used (i.e. depending on the stack variable)
6. Static routing is configured for both the environments
7. Configurations mentioned in step 1 for linux environment
8. Names of the files for storing log data is specified
9. Queue configurations (queue management and tracing queue size) for buffers in routers are specified.
10. Installation of PacketSink and BulkSend

    For ns-3: For BulkSend you also include the CwndChange function for it to log the cwnd value as soon as it changes

    For linux: The cwnd value is logged (fethed later by a script) every 0.01 seconds using the GetSSStats function
11. Simutation specifics