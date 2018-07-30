# Basics
* #### Total supply
    * The supply starts at 50 per block, halving every 4 years.
    * Giving us about 21 Million total capacity.

* #### Proof of Work 
    We use a custom POW based on IO.  See [[Technical-Design]]

* #### "Illegal Reflective" or "Protobuf Unsafe" errors
    Ignore for now. - [[Issue|https://github.com/snowblossomcoin/snowblossom/issues/37]]

* #### Address Format
    `snow:address` and `address` are both valid formats.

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

# Miner 

* #### Snowfield?
    * Miners are **required** to have the latest or greater snowfield.
    * [Determine the current **activated_field**](https://explorer.snowblossom.org/)
    * It is suggested you [download/torrent](https://snowblossom.org/snowfields/index.html) the current field
    * You may slowly generate it by setting `autosnow=true` in your `miner.conf`
    * the path looks like `snowblossom_home/snow/snowblossom.#/*`

* #### Can I mine in RAM?
    * You must have enough ram for the current field + OS
    * Windows likely requires `memfield=True`
    * Linux will automatically load files into ram

* #### Directory Not Present
    Make sure the you have the snowfield in place.

* #### GPU mining possible?
    Since the POW is IO based, it's hard to say exactly if this will ever be feasible.  For now, no.

* #### When will the mining field change?
    * The snowfield increases each time the average difficulty doubles.
    * The difficulty may drop again, but the activated snowfield is permanent.
    * [Here, you may review the code that determines the exact difficulties for each activation](https://github.com/snowblossomcoin/snowblossom/blob/master/lib/src/NetworkParamsProd.java#L30-L41)

# Network Diagram
[[images/modules.png]]