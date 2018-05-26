These things aren't necessarily going to be included, they are just ideas.

## Time shifted multisig

Although Snowblossom already implements [FSFA](https://www.yours.org/content/bitcoin-cash--bch--is-effectively-quantum-computing-attack-resistant-adbcd22b87b9) it would be nice to have a further protection.  In an environment where private keys can be derived from any visible public keys, a user would be counting on their transaction being adopted into the mempool and nodes rejecting any double spends.

The idea here is to in some way announce a transaction without revealing the public keys and signatures yet.  That would be easy, a transaction would be broadcast without public keys or signatures but then the network wouldn't be able to tell if it was a legit transaction likely to be signed and confirmed or spam.

So the idea is to have a multisig address and initially sign it with just a subset of the needed signatures.  Then after that transaction is provisionally accepted (utxos marked as used, transaction goes into a block as an incomplete transaction).  Then some time later, the sender can sign the transaction the rest of the way and the transaction gets included all the way.

This way, we eliminate the race of depending on FSFA in a quantum broken world.  There are some problems, for example with Snowblossom's current address spec structure we can't claim an address without revealing all the public keys.  This is easily solvable by changing the hashing format of the spec structure.  This would also complicate a bunch of UTXO code, but that isn't too terrible.  We would also need a threshold to expire an incomplete transaction and open the UTXOs up for use again if it is isn't fully signed in some defined number of blocks.
