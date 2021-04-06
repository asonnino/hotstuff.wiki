This repo provides a minimal implementation of the 2-chain variant of the HotStuff consensus protocol. The codebase has been designed to be small, efficient, and easy to benchmark and modify. It has not been designed to run in production but uses real cryptography ([dalek](https://doc.dalek.rs/ed25519_dalek)), networking ([tokio](https://docs.rs/tokio)), and storage ([rocksdb](https://docs.rs/rocksdb)).

This wiki documents the codebase, explains its architecture and provides a step-by-step tutorial on how to benchmark it. It also explains how to parametrize and run benchmarks, and how to read and interpret the results.

* [[Codebase]]
    * Overview
    * Consensus
    * Mempool 
    * Node  
* Benchmarks
    * [[Install]]
    * [[Local Benchmarks]]
    * [[AWS Benchmarks]]
    * [[Interpreting the Results]]
