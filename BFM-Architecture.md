**BFM Instance Check PostgreSQL Server Instance**
```mermaid
sequenceDiagram
    BFM Watchdog-> Minipg Service: Is PostgreSQL alive?
    loop Every 5 seconds
        BFM Watchdog-->Minipg Service: Service is running with PID xxxx!
    end
```
[Code segment](https://github.com/bisoftbilgi/bfm/blob/98f5b17a168f3b2cb67cb2a08879205555da7a5d/src/main/java/com/bisoft/bfm/scheduler/ClusterCheckScheduler.java#L84)

**BFM Instance Check if the pair BFM Server is alive**
```mermaid
sequenceDiagram
    BFM Master-> BFM Standby: Am I master BFM?
    loop Every 11 seconds
        BFM Master-->BFM Standby: Pair Status
    end
```

[Code Segment](https://github.com/bisoftbilgi/bfm/blob/98f5b17a168f3b2cb67cb2a08879205555da7a5d/src/main/java/com/bisoft/bfm/scheduler/ClusterCheckScheduler.java#L43)