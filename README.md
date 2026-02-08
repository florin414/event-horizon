# EventHorizon 🕳️⚡

![Rust](https://img.shields.io/badge/rust-1.75%2B-orange)
![Latency](https://img.shields.io/badge/latency-%3C10%C2%B5s-blue)
![Architecture](https://img.shields.io/badge/pattern-LMAX%20Disruptor-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

**EventHorizon** is a deterministic, high-performance matching engine designed for the microsecond era.

Written in **Rust**, it eliminates the unpredictability of Garbage Collection and runtime overhead. The architecture prioritizes **mechanical sympathy**—aligning data structures with CPU cache lines and avoiding thread contention using a lock-free design inspired by the LMAX Disruptor.

> **Performance Goal:** To process over 1 million orders per second with a p99 latency under 10 microseconds on standard commodity hardware.

## 🏗️ Architectural Principles

### 1. The Single Writer Principle (No Locks)
Traditional engines use `Mutex` or `RwLock` to protect the Order Book, causing context switches under load.
* **EventHorizon** uses a single-threaded execution model for the core matching logic.
* Input is fed via a **Ring Buffer** (Disruptor pattern), allowing the CPU prefetcher to keep data hot in L1/L2 cache.

### 2. Zero-Copy & Arena Allocation
Memory allocation (`malloc`/`free`) is non-deterministic.
* **Ingestion:** Packets are read directly from the NIC ring buffer (using `io_uring` or kernel bypass techniques) into pre-allocated memory arenas.
* **Order Objects:** Orders are never allocated on the heap during runtime; they are "claimed" from a reusable pool.

### 3. Data Structures
The Order Book is implemented not as a standard `BTreeMap`, but as flat, cache-friendly arrays (Price Ladders) to minimize pointer chasing.

## 🛠️ Tech Stack

* **Language:** Rust (Release profile with LTO enabled)
* **Concurrency:** Atomic primitives (`std::sync::atomic`), generic Ring Buffer implementation.
* **Networking:** UDP Multicast for market data, TCP for order entry.
* **Serialization:** Binary protocol (SBE - Simple Binary Encoding) for minimal overhead.

## 🚀 Throughput vs. Latency Trade-off

EventHorizon optimizes for **Latency** over Throughput.
* We pin the matching thread to a dedicated CPU core (`taskset`).
* We busy-spin rather than sleep to avoid the cost of waking up the thread (saving ~3-5µs).

## 📦 Getting Started

### Prerequisites
* Rust (Nightly toolchain recommended for SIMD optimizations)
* Linux environment (for CPU affinity tools)

### Running the Benchmark
```bash
# Run the matching engine with the synthetic load generator
cargo run --release --bin benchmark -- --orders 1000000
