Sink Mode is a minimal blackhole service that accepts traffic on configured ports and returns no meaningful response, while optionally logging metadata for analysis.
Conceptually, it behaves like a network null route or `/dev/null`, allowing operators to observe unsolicited or malicious activity targeting exposed endpoints.

### Role and Goals

The primary goal of Sink Mode is to provide a low‑interaction, low‑overhead endpoint that quietly records who is connecting and how, without offering a real service.
It is designed to be safe to expose on the public internet, inexpensive to run, and easy to integrate with more advanced deception mechanisms.

Typical use cases include passive logging of malicious behavior, studying automated scanners and bots, and understanding what generic internet noise targets open ports.

### High‑Level Architecture

Sink Mode is implemented as a pipeline composed of the following components.

- Listener: Binds to TCP and HTTP ports and accepts incoming connections without revealing any special behavior.
- Classifier: Extracts minimal metadata such as source IP, port, protocol, and basic handshake or request information into a `SinkContext`.
- Fingerprinter: Derives fingerprints from headers, User‑Agent strings, TLS ciphers, JA3 signatures, and repetition over time.
- Sink Engine: Applies a configured blackhole strategy, such as immediate close, silent drop, or generic response, without forwarding traffic to real backends.
- Logger and Observer: Emits compact events describing connections and fingerprints for downstream storage, search, and analytics.
- Runtime and CLI: Provides configuration loading, lifecycle management, and a `voidcast sink` command‑line interface.

### Mermaid Architecture Diagram

```mermaid
flowchart LR
    subgraph Client
        C["Remote client or bot"]
    end

    subgraph Voidcast_Sink["Voidcast - Sink Mode"]
        L["Listener TCP HTTP"]
        CL["Classifier IP protocol basic parse"]
        FP["Fingerprinter UA TLS JA3 patterns"]
        SE["Sink Engine close drop 200 slow"]
        LG["Logger and Observer"]
    end

    C --> L --> CL --> FP --> SE
    FP --> LG
    SE --> LG
    SE -->|"no meaningful response"| C

```

This diagram shows the flow of a connection from a remote client through the Sink Mode pipeline, ending in a blackholed response and a logged metadata event.

### Data Model

Sink Mode uses a lean per‑request structure, `SinkContext`, shared across the pipeline.

```ts
type SinkContext = {
  id: string
  protocol: 'tcp' | 'http' | 'tls'
  receivedAt: number
  clientIp: string
  clientPort: number

  // Optional layer‑7 fields
  method?: string
  uri?: string
  headers?: Record<string, string>
  userAgent?: string
  tlsInfo?: {
    version: string
    cipherSuite: string
    ja3?: string
  }

  // Derived
  fingerprintTags: string[]
  repeatCount?: number

  // Behavior knobs
  sinkStrategy: 'immediate-close' | 'silent-drop' | 'generic-200' | 'slow-drain'
}
```

This context captures enough information for classification, fingerprinting, and logging while avoiding the overhead of full payload storage by default.

### Fingerprinting and Logging

Fingerprinting focuses on extracting cheap but informative metadata from each connection.
Examples include IP address, header sets, User‑Agent strings, TLS versions and cipher suites, and JA3‑style fingerprints.

Each logged event typically contains at least the following fields.

- Timestamp, client IP, and client port.
- Protocol type and high‑level request information such as HTTP method and URI, where applicable.
- Selected headers with optional redaction of sensitive values.
- TLS metadata including version, cipher suite, and any derived fingerprint hashes for encrypted connections.
- One or more fingerprint tags that classify behavior, such as scanner patterns or known tooling signatures.

Payload bodies are generally not stored by default, keeping Sink Mode lightweight while still providing useful intelligence for traffic characterization.

### Sink Strategies

Sink Mode supports several strategies for disposing of traffic, allowing operators to control on‑wire behavior without increasing interaction level.

- Immediate close: Accept the connection and close it as soon as minimal data has been read, providing a fast but non‑interactive blackhole
- Silent drop: Read and discard data without sending any response until a configured timeout is reached.
- Generic 200/OK: For HTTP, return a small, generic response such as a blank page or minimal JSON document regardless of the request.
- Slow drain: Intentionally read slowly or send infrequent keep‑alive bytes to emulate a misbehaving or overloaded service.

Strategies can be configured globally per process or per listener, depending on deployment needs, without requiring the full programmable rule engine used in Drift Mode.

### Integration with Observability and Other Modes

Sink Mode integrates with the shared Observer and CLI tooling used by other Voidcast components.
Events produced by Sink Mode can be tailed, filtered, and analyzed using the same `voidcast obsv` workflows employed for Mirage and Drift.

In multi‑layer deception deployments, Sink Mode often serves as a quiet outer perimeter.
Metadata and fingerprints from Sink Mode can later be used to define routing or promotion rules in Drift Mode, selectively forwarding specific sources into deeper honeypots or replay services.

### Configuration and CLI

Sink Mode configuration is intentionally minimal, focusing on listeners, strategies, and logging policy.

Example configuration.

```yaml
listeners:
  - name: blackhole-http
    mode: sink
    port: 8080
    protocol: http
    strategy: generic-200

  - name: blackhole-tcp
    mode: sink
    port: 2222
    protocol: tcp
    strategy: silent-drop

logging:
  sink:
    enabled: true
    includeHeaders: ["User-Agent", "Host"]
    storeBodies: false
```