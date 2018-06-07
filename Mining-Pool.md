The mining pool software is super alpha and has barely been tested.  I expect there will be more bugs.

It is missing very important features.

* It does not save share state to disk, so on restart the state is all gone
* It does not prune shares, ever.  so that means it isn't doing PPLNS right and will eventually run out of ram.
* reporting to shackleton for stats
* reporting hash rate
* scaling share target with miner hash rate

However, to run it:
# Pool Server
```
bazel build :all
bazel-bin/MrPlow plow.conf
```
plow.conf needs:
```
node_host= (node to connect to)
pool_address= (address to pay pool fee)
pay_the_duck=0.00 (Percentage to pay to fireduck out of each block.  Completely optional).
pool_fee=0.01 (percentage to pay the pool address out of each block.  Note: 0.01 = 1%)
```
You can set the pool_fee really low, but it can't be zero due to needing somewhere to allocate the block reward before there are any shares.

# Mining Client

Miners need to run bazel-bin/PoolMiner.  Same config as miner.  It will default to port 23380, which is where the pool server runs.



