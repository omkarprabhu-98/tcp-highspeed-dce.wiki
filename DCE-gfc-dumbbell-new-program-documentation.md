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

- Run the ss command for the process running linux stack 
    ```cpp
    static void GetSSStats (Ptr<Node> node, Time at, std::string stack)

    ```