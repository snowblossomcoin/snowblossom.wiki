# Snowblossom Cryptocurency

![tree](https://snowblossom.org/img/baretree-small.jpg)

Snowblossom is a fresh and new cryptocurrency based on entirely new code.  It is designed to be as simple as possible while having all the features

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
| EC secp256k1 (compressed) | 33 | 71 | Just like Bitcoin |
| EC secp256k1 | 56 | 71 | |
| EC secp384r1 | 72 | 103 |  |
| EC secp521r1 | 90 | 138 |  |
| EC sect571k1 | 96 | 149 |  |
| EC sect571r1 | 96 | 151 |  |
| RSA | key_size/8 + 30 | key_size/8 | Pick your own key size |
| DSA 3072 | 1227 | 70 | |
| DSTU4145 | 62 to 95 | 44 to 110 | Size options go from DSTU 4145-163 to DSTU 4145-431 |


Sizes could vary slightly



### Multi-algorithm Multi-sig
### Chain based voting clearly implemented
### Separate node and wallet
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
