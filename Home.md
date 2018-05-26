# Snowblossom Cryptocurrency

![tree](https://snowblossom.org/img/baretree-small.jpg)

Snowblossom is a fresh and new cryptocurrency based on entirely new code.  It is designed to be as simple as possible while having all the features

## Launch Plan

When Bitcoin block #523850 occurs, the hash will be used as the required first remark of block zero of snowblossom.
So anyone can wait for that and start mining. That way no one has any particular advantage.  No premining, no ICO.

[NetworkParamsProd.java](https://github.com/snowblossomcoin/snowblossom/blob/master/src/NetworkParamsProd.java#L58)


## New Features

### IO based Proof of Work

Snowblossom uses a Proof-of-Work (PoW) function that uses a large deterministically generated
file as part of the calculation.  This means that mining will be IO limited.

The objective is to have a PoW such that a modern gaming machine with commodity hardware will always be competitive with exotic custom hardware.  Gamers love fast IO so any major advances in large and fast disks or memory should quickly make it into the PC gaming space.  Sure, someone could build a large array of super fast memory but it is unlikely to be more than a small multiplier faster than current PC memory technology.

Right now with Bitcoin, about a $1000 investment can get you an ASIC that runs at about 10 TH (terahashes/s) while a modern gaming GPU of similar price can probably get about 200 MH/s.  That is a 50,000x speed improvement, which means that Bitcoin mining is completely dominated by those willing to buy extremely custom hardware for the purpose.  This isn't necessarily bad, but I think an ecosystem with a larger number of small miners is likely to be healthier than one with a small number of large miners.


### Space efficient signing

Signing is done at the transaction level, not the input level so if there are multiple inputs that need the same public key, a single signature signs for them all.  This makes spending a bunch of small inputs much more efficient in transaction size and computation time.

### Multiple signing algorithms supported

Snowblossom supports the following signing algorithms.  The user can pick whichever ones they want to use.

| Algorithm | Public Key Size | Signature Size | Notes |
| --- | --- | --- | --- |
| EC secp256k1 (compressed) | 33 | 71 | Just like Bitcoin - standard |
| EC secp256k1 | 56 | 71 | |
| EC secp384r1 | 72 | 103 |  |
| EC secp521r1 | 90 | 138 |  |
| EC sect571k1 | 96 | 149 |  |
| EC sect571r1 | 96 | 151 |  |
| RSA | key_size/8 + 30 | key_size/8 | Pick your own key size |
| DSA 3072 | 1227 | 70 | |
| DSTU4145 | 62 to 95 | 44 to 110 | Size options go from DSTU 4145-163 to DSTU 4145-431 |

Sizes vary slightly.  This is just a rough idea.

### Multi-algorithm Multi-sig

Snowblossom supports multisignature addresses that can take any number and combination of signing algorithms.
For example, a user could combine standard secp256k1 keys just like Bitcoin multisig.  Or could combine algorithms to meet a specific need.

### Quantum resistant signing

It is estimated by people much smarter than I that 256-bit elliptic curve (like bitcoin uses) could be broken by a quantum computer with about 1600 qubits.  RSA is expected to take 2x the key size (in bits) in qubits.

So a reasonable long term storage multisignature scheme might be a 3of3 consisting of:
* standard secp256k1 - in case someone breaks factoring to break RSA
* RSA 8192-bit - in case someone builds a quantum computer with a few thousand qubits
* DSTU 4145 - just to include something a bit different

This is enabled in the SnowBlossomClient.  Simply put "key_mode=qhard" in your configuration before you make your wallet.


[QHard TX](https://explorer.snowblossom.org/?search=5dc53f864b6d060f218284121e67c3da85ede422ebe28786510dd3ea371c79b0)

Note: the public keys and signature (which need to be included in a spending transaction will be large for that large of RSA).  A transaction spending such a scheme would be at least 4k plus normal transaction overhead, so probably around 4.4k.  Compare to a regular standard EC transction, which is around 270 bytes.

So it might cost more in fees but could easily be worth it.

Also, since Snowblossom is designed to support multiple signing algorithms, if someone comes up with a new signing method it can easily be added.

* [EC - Quantum_computing_attacks](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography#Quantum_computing_attacks)
* [how-many-qubits-are-required-to-break-rsa-2048-or-4096-with-a-universal-quantum](https://crypto.stackexchange.com/questions/35137/how-many-qubits-are-required-to-break-rsa-2048-or-4096-with-a-universal-quantum)

### Chain based voting clearly implemented

To keep things simple, each block header has a spot in the protocol where miners can clearly signal agreement or disagreement to numbered proposals.  This is both clear and space efficient. 

### Separate node and wallet

In my opinion, a cryptocurrency node is like a big public database, which as the public transaction ledger, it is.  For security and isolation reasons it makes sense for that to be separate from the wallet software which holds the private keys.  Ideally for privacy a user would only use a node that they directly control, however it is nice to be able to have that node physically or logically separated from the very important private keys.

Snowblossom is build where each node acts as a server to light weight clients (like electrum server in bitcoin) and the client can use any node (again, ideally one controlled by the wallet owner).

### UTXO in Block Header

Since the nodes are designed to serve light clients, we've build the UTXO (Unspent Transaction Output) merkle root into the block header.  This way, the nodes can provide cryptographic proof that the results they are giving to clients are the whole and complete truth.  If a node made up or omitted or modified an output the hashes would no longer match and it would be obvious to a client checking the data.

### Clean new implementation

Most cryptocurrencies are code forks of the bitcoin C++ code base.  Snowblossom is a completely fresh java implementation.  This could be good or bad depending on how it goes, but at least it is something different.

## Regular Cryptocurrency Features

It has the normal things, of transactions going into blocks

* Child-pays-for-parent (CPFP)
* Transaction immutability
* Double-spend protection
* Resilient peer-to-peer network
* Decentralized design
* Halfing-block reward over time
* First Seen First Added [FSFA](https://www.yours.org/content/bitcoin-cash--bch--is-effectively-quantum-computing-attack-resistant-adbcd22b87b9)
