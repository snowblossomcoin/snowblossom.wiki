The mining pool software is super basic.

It is missing very important features:
 
* reporting to shackleton for stats
* reasonable rate reporting for workers or total
 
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
db_type=rocksdb 
db_path=plowdb (this must be different from the node db location) 

rpc_port=12221 (optional)
``` 
You can set the pool_fee really low, but it can't be zero due to needing somewhere to allocate the block reward before there are any shares. 

## RPC

If an rpc_port is specified, then MrPlow supports RPC commands.
* getfoundblocks - returns number of found blocks and lists them, most recent first

```
curl -d '{ "jsonrpc": "2.0", "method":"getfoundblocks", "id":"whatever"}' http://localhost:13331/

{
  "result": {
    "found_blocks": 6,
    "hashes": [
      "000000ee7e172390dbd6a477aad2d5be6c4abe531f13efe16f95e0d83e6d0e21",
      "00000027caf1e5f135ef523dc6b44f8eb338fe8a5c3bfb55734a15b0f99cb486",
      "000000e804d55f2253f2df37d83028b6643f680d0e01edcf663e907790b57d19",
      "0000007758531fd85463dc4e2ec8a3b803655cfab6f4ba11e904d4e297849068",
      "000000c6fd193a348ed4dfb01e32bd7947a85e6acda62647aa0beadb6c835fac",
      "000000202452850901943ce74b8e3b55fc51b30ac21259ba21b090715a7182d3"
    ]
  },
  "id": "whatever",
  "jsonrpc": "2.0"
}
```


* getstats - returns a variety of current statistics
```
curl -d '{ "jsonrpc": "2.0", "method":"getstats", "id":"whatever"}' http://localhost:13331/ | jq .


{
  "result": {
    "found_blocks": 7,
    "share_map": {
      "snowtest:czq7040pjz97vt3smu5maz594juw033duaf4v6yu": 22
    },
    "rates": {
      "total": {
        "60000": 69905.06666666667,
        "300000": 13981.013333333334,
        "900000": 4660.337777777778,
        "3600000": 1165.0844444444444
      },
      "miners": {
        "snowtest:czq7040pjz97vt3smu5maz594juw033duaf4v6yu": {
          "60000": 69905.06666666667,
          "300000": 13981.013333333334,
          "900000": 4660.337777777778,
          "3600000": 1165.0844444444444
        }
      }
    },
    "connections": 1
  },
  "id": "whatever",
  "jsonrpc": "2.0"
}

```

 
# Mining Client 
 
Miners need to run bazel-bin/PoolMiner.  Same config as miner.  It will default to port 23380, which is where the pool server runs. 