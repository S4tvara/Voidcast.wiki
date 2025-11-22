**Voidcast** is a programmable **blackhole proxy and honeypot toolkit** that lets developers, security engineers, and network explorers **simulate, sink, replay, or redirect traffic** — all while staying invisible.

> "Send it into the void — and listen to what screams back."

###  Core Idea

**Voidcast** is a programmable, modular **traffic sink and deception layer**. Imagine it as a black box that sits on a network or local machine, **listening to incoming connections** — and then deciding what to do with them:

### 1. **Sink Mode (Black hole)**

- Traffic is accepted on a port (e.g., HTTP, TCP), but nothing meaningful is returned.
- Think of it like a `nullroute` or `/dev/null` for the network.
- You can optionally **log metadata**:
    - Source IPs
    - Headers
    - Repeated requests
    - Fingerprints (User-Agent, TLS ciphers, etc.)

> This mode is useful for quietly logging malicious behavior or seeing what bots try to do with your open ports.
> 

### 2. **Mirage Mode (Fake Replay Server)**

- Incoming requests are **matched** and **responded to** with pre-defined responses (e.g., fake JSON, files, HTML).
- You can set up a **DSL or scripting engine (JS/Lua)** to define how to reply.
- Can mimic:
    - Login portals
    - Admin panels
    - APIs
    - IoT devices

> Used to deceive scanners, emulate services in interviews, or create honey-lures.
> 

### 3. **Drift Mode (Dynamic Proxy)**

- Requests are **conditionally forwarded** to real destinations, based on:
    - Headers
    - IP
    - URI patterns
    - Timing
- Optionally **inject delays**, alter headers, or mutate payloads before forwarding.

> Great for testing retries, simulating flaky APIs, or luring deeper into a honeynet.

## Features

| Feature | Description |
| --- | --- |
| **Blackhole Sink** | Drop traffic silently at the socket or layer-7 level — optionally log metadata for post-mortem |
| **Mirage Mode** | Replay fake responses to mimic legitimate services (HTTP, TCP, etc.) |
| **Tunnelcasting** | Dynamically proxy or redirect requests to real or fake backends |
| **Traffic Introspection** | CLI tool to inspect, tail, and filter traffic in-flight |
| **Programmable Rules** | Write rules in JavaScript/Lua/DSL to match, mutate, or mislead requests |
| **Deception Hooks** | Trap automated scanners, bots, and pentesters — log behavior or redirect into bait endpoints |

## Use Cases

- **Security teams** building deceptive perimeters
- **Developers** needing traffic mirroring, mutation, or controlled failure zones
- **Interview demos** to simulate misbehaving or unreleased APIs
- **Capture-the-flag (CTF) hosts** setting up traps or lures
- **Testing networks** for faulty clients, retries, edge-case handling


