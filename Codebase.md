TODO


The mempool is fairly separated from consensus. The mempool receives clients’ transactions, batch them into payloads (of configurable size) and broadcast them to other nodes. Whenever consensus needs to create a block, it queries its local mempool for the hash of one or many payloads to include in its block. Consensus is then reached on the hashes of payloads.