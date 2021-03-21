After cloning the repo and [installing all dependencies](https://github.com/asonnino/hotstuff/wiki/Install), you can use [Fabric](http://www.fabfile.org/) to run benchmarks on your local machine. 

### Parametrize the benchmark
Locate the task called 'local' in the file [fabfile.py](https://github.com/asonnino/hotstuff/blob/main/benchmark/fabfile.py):
```
@task
def local(ctx):
    ...
```
The task specifies two types of parameters, the *benchmark parameters* and the *nodes parameters*.

```
bench_params = {
    'nodes': 4,
    'rate': 1_000,
    'tx_size': 512,
    'duration': 20,
}
```

```
node_params = {
    'consensus': {
        'timeout_delay': 1_000,
        'sync_retry_delay': 10_000,
        'max_payload_size': 500,
        'min_block_delay': 0
    },
    'mempool': {
        'queue_capacity': 10_000,
        'sync_retry_delay': 10_000,
        'max_payload_size': 15_000,
        'min_block_delay': 0
    }
}
```

### Run the benchmark
Once you specified both bench_params and node_params as desired, run:
```
$ fab local
```
This command first recompiles your code in `release` mode (which may take a long time the first time you run it), it then generates the configuration files and keys for each node, and runs the benchmarks with the specified parameters. It finally parses the logs and displays a summary of the execution similarly to the one below.
```
-----------------------------------------
 SUMMARY:
-----------------------------------------
 + CONFIG:
 Committee size: 4 nodes
 Input rate: 1,000 tx/s
 Transaction size: 512 B
 Execution time: 20 s

 Consensus max payloads size: 500 B
 Consensus min block delay: 0 ms
 Mempool max payloads size: 15,000 B
 Mempool min block delay: 0 ms

 + RESULTS:
 Consensus TPS: 966 tx/s
 Consensus BPS: 494,627 B/s
 Consensus latency: 1 ms

 End-to-end TPS: 966 tx/s
 End-to-end BPS: 494,576 B/s
 End-to-end latency: 4 ms
-----------------------------------------
```

The [next section](https://github.com/asonnino/hotstuff/wiki/AWS-Benchmarks) provides a step-by-step tutorial to run benchmarks on [Amazon Web Services (AWS)](https://aws.amazon.com).