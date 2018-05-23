# Installing

* [Quickstart Windows](https://github.com/snowblossomcoin/snowblossom/wiki/Quickstart-Windows)
* [Quickstart Debian/Ubuntu](https://github.com/snowblossomcoin/snowblossom/wiki/Quickstart---Debian---Ubuntu)

# Usage

1. Create a wallet. `SnowBlossomClient <conf>`
2. Use your snow:address to receive funds
3. Send snow with `SnowBlossomClient <conf> send <amt> <dest_address>`

---

# Networks 

Each of the configs has a line for which network to use.  If not specified, it will default to the main snowblossom network.


## Prod - snowblossom

``network=snowblossom``

The production main network. 

[NetworkParamsProd](https://github.com/snowblossomcoin/snowblossom/blob/master/src/NetworkParamsProd.java)

## Testnet - teapot

``network=teapot``
The testing network.  Use for evaluating software, new features, testing, etc.

[NetworkParamsTestnet](https://github.com/snowblossomcoin/snowblossom/blob/master/src/NetworkParamsTestnet.java)

## Regtest - spoon

``network=spoon``

Local testing and unit tests.  There should be no p2p networking happening, just for single system tests.

[NetworkParamsRegtest](https://github.com/snowblossomcoin/snowblossom/blob/master/src/NetworkParamsRegtest.java)

