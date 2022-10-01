```mermaid
sequenceDiagram
    BFM Watchdog-> Minipg Service: Is PostgreSQL alive?
    loop Every 11 seconds
        BFM Watchdog-->Minipg Service: Service is running with PID xxxx!
    end
```