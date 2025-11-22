- Requests are **conditionally forwarded** to real destinations, based on:
    - Headers
    - IP
    - URI patterns
    - Timing
- Optionally **inject delays**, alter headers, or mutate payloads before forwarding.

> Great for testing retries, simulating flaky APIs, or luring deeper into a honeynet.
>