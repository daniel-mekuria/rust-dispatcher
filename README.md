# rust-dispatcher

A Rust message routing engine for distributed systems. Implements a segmented, partitioned message queue with replication for fault-tolerant message delivery.

## Overview

Distributed systems need reliable message delivery with ordering guarantees, persistence, and the ability to survive node failures. Dispatcher provides a message queue implementation built on a segmented log architecture, similar to how Kafka is designed but implemented entirely in Rust.

## Structure

```
src/          - Core source code
benches/      - Benchmark suites
examples/     - Usage examples
Cargo.toml    - Project manifest
```

## Features

- **Segmented log storage** — messages stored in append-only segments for efficient reads
- **Partitioning** — topics split across partitions for parallel consumption
- **Replication** — partition replicas for fault tolerance
- **Consumer groups** — coordinated consumption across multiple consumers
- **Backpressure** — flow control to prevent slow consumers from causing memory pressure
- **Metrics** — built-in Prometheus metrics endpoint

## Getting Started

### As a library

```rust
use dispatcher::Broker;

let mut broker = Broker::new()
    .with_storage("/var/lib/dispatcher")
    .with_partition_count(4)
    .with_replication_factor(3);

broker.create_topic("events", 8)?;

// Produce
broker.send("events", 0, b"payload")?;

// Consume
let mut consumer = broker.consumer("events", "my-group")?;
while let Some(msg) = consumer.poll()? {
    println!("offset={} payload={:?}", msg.offset, msg.payload);
    consumer.commit(msg.offset)?;
}
```

### Run as a standalone broker

```bash
cargo run --release -- serve --config dispatcher.toml
```

### Benchmarks

```bash
cargo bench
```

## Configuration

```toml
[broker]
data_dir = "/var/lib/dispatcher"
port = 9092

[replication]
factor = 3
fetch_timeout_ms = 5000

[retention]
max_bytes = 10737418240  # 10 GB
max_hours = 168          # 7 days
```

## Architecture

The broker uses a segmented log for each partition. Messages are appended to the active segment and served to consumers by offset. Old segments are deleted based on retention policies. Replication follows a leader-follower model with ISR (in-sync replicas) tracking.

See `examples/` for integration patterns.

## License

MIT
