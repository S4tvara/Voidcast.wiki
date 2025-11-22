**Voidcast** is a programmable **blackhole proxy and honeypot toolkit** that lets developers, security engineers, and network explorers **simulate, sink, replay, or redirect traffic** all while staying invisible.

## Features

| Feature               | Description                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------------------|
| **Sink Mode (Blackhole Sink)**| Silently drop traffic at socket or layer-7, with optional metadata logging for analysis         |
| **Mirage Mode (Fake Replay Server)**| Replay fake responses to emulate real services (HTTP, TCP, etc.)                                |
| **Drift Mode (Dynamic Proxy)**     | Dynamically proxy or redirect requests to real or decoy backends                                |
| **Traffic Introspection** | CLI tool to inspect, tail, and filter traffic in real time                               |
| **Programmable Rules**| Define matching/mutation logic via JS/Lua/DSL                                                   |
| **Deception Hooks**   | Trap bots, scanners, and pentesters; log behavior or redirect to bait endpoints                |

## Use Cases

- **Security teams** building deceptive perimeters
- **Developers** needing traffic mirroring, mutation, or controlled failure zones
- **Interview demos** to simulate misbehaving or unreleased APIs
- **Capture-the-flag (CTF) hosts** setting up traps or lures
- **Testing networks** for faulty clients, retries, edge-case handling


