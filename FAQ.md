# Basics
* #### Total supply
    * The supply starts at 50 per block, halving every 4 years.
    * Giving us about 21 Million total capacity.

* #### Proof of Work 
    We use a custom POW based on IO.  See [Technical-Design]

* #### "Illegal Reflective" or "Protobuf Unsafe" errors
    Ignore for now. - [[Issue|https://github.com/snowblossomcoin/snowblossom/issues/37]]

# Node
* #### Do I have to run a node?
    It's highly suggested and relatively easy.  Everything relies on them, although the clients and miners are light and can connect to any node.
   
* #### RocksDB Error
    Edit `configs/node.conf` and set `db_type=lobstack` - 
 [[Issue|https://github.com/snowblossomcoin/snowblossom/issues/32]]

* #### Block too far into the Future
    Make sure your clock is correct.

# Client 
* #### IO Exception
    Make sure the node is running.

# Mining 

* #### Snowfield?
    * Miners are **required** to have the latest or greater snowfield.
    * [Determine the current **activated_field**](https://explorer.snowblossom.org/)
    * It is suggested you [download/torrent](https://snowblossom.org/snowfields/index.html) the current field
    * You may slowly generate it by setting `autosnow=true` in your `miner.conf`
    * the path looks like `snowblossom_home/snow/snowblossom.#/*`

* #### Directory Not Present
    Make sure the you have the snowfield in place.

* #### GPU mining possible?
   Since the POW is IO based, it's hard to say exactly if this will ever be feasible.  For now, no.