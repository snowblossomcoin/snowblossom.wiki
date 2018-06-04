```
##########
# COMMON
##########
# the network to use (snowblossom/mainnet, teapot/testnet, spoon/regtest)
network=snowblossom

# build transaction index
#tx_index=1

# logging configuration
#log_config_file=logging.conf



##########
# NODE
##########
# database
# (rocksdb, lobstack)
db_type=rocksdb
db_path=node_db/mainnet

# mainnet=2338, testnet=2339
service_port=2338



##########
# MINER
##########
node_host=localhost
#node_port=

# location of "snow" fields for mining
snow_path=snow/mainnet

# automatically generate mining snow files
# CAUTION! INTENSIVE!  You may wish to torrent instead.
# will greatly slowdown mining during
# torrents: https://snowblossom.org/snowfields/index.html
#auto_snow=true

# pick an address (at random for now) from this wallet to mine to
mine_to_wallet=wallets/mainnet
# or mine to address
#mine_to_address=

# number of cpu threads to commit to PoW
#threads=8

# add a public comment to the blocks you mine
#remark=
```