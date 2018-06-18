### Node - RocksDB Error

Edit `configs/node.conf` and set `db_type=lobstack` - 
 [[Issue|https://github.com/snowblossomcoin/snowblossom/issues/32]]

### "Illegal reflective" or "Protobuf Unsafe" Errors

Ignore for now. - [[Issue|https://github.com/snowblossomcoin/snowblossom/issues/37]]

### Miner - Directory Not Present

* Get `activated_field` number from https://explorer.snowblossom.org/
* Make sure it's downloaded to your snow folder, eg `snow/snowfield.#/`

### Miner - We seem to be stalled

Make sure the **Node** is running

## Client - io exception

Make sure the **Node** is running

## Node - Block too Far into the Future

Check that your clock is correct.

## Miner - Is GPU mining possible?

Not really.  This is block io based.