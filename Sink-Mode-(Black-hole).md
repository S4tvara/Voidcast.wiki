- Traffic is accepted on a port (e.g., HTTP, TCP), but nothing meaningful is returned.
- Think of it like a `nullroute` or `/dev/null` for the network.
- You can optionally **log metadata**:
    - Source IPs
    - Headers
    - Repeated requests
    - Fingerprints (User-Agent, TLS ciphers, etc.)

> This mode is useful for quietly logging malicious behavior or seeing what bots try to do with your open ports.
>