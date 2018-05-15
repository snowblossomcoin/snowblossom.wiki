# Technical Design

## Wire protocol

The basis of the wire protocol is [protocol buffers](https://developers.google.com/protocol-buffers/) over [GRPC](https://grpc.io/).  This allows to quickly and clearly define a set of messages and APIs for peer to peer and node to client communications.

The core of this is the [snowblossom.proto](https://github.com/snowblossomcoin/snowblossom/blob/master/proto/snowblossom.proto) file which lays it all out.

## Transaction Structure

Transactions consist of a transaction inner part and a list of signatures.

The inner part contains all the inputs, outputs, address claims, fee.  Basically, everything about the transaction.  Protobuf gives us a fast and terse binary serialization of messages.  However it does not guarantee that a message will serialize the same way, so we keep the transaction inner as bytes rather than sending it over the network as a proto.  That way, those bytes can be hashed to get us our consistent transaction id.  The signatures are outside of that transaction inner so don't effect its hashing, which is good since the signatures are signing the hash of the transaction inner.

The transaction inputs and outputs are what you would expect.  The address claims are a bit different.

All addresses are 20-bytes which is the hash of an AddressSpec, called an AddressSpecHash.  An address spec is basically a mutlisig definition.  It defines a number of required signers and a number of public keys (along with their signing algorithms).  A simple one key address then is a 1of1 multisig with a single public key.

Anyways, as above, we can't just serialize the AddressSpec and expect that to always give the same bytes.  Also, we want to be able to recreate the address spec from just the public keys so the address spec has a defined hashing method which is described in the comments of [snowblossom.proto](https://github.com/snowblossomcoin/snowblossom/blob/master/proto/snowblossom.proto).

Getting back to transaction, a transaction output is spendable by a specific address spec hash.  So to spend that output a transaction has to 'claim' it by including the AddressSpec that hashes to that AddressSpecHash.  If there are multiple inputs that spend from the same AddressSpecHash, a single claim covers them all.  Then the transaction signatures will have to have sufficient signatures to satisfy the terms of the claim address specs.

## Public Keys

The public keys used in the AddressSpec are x.509 encoded public keys with the exception of SIG_TYPE_ECDSA_COMPRESSED, which is the byte 03 followed by 32-bytes of the EC point X (just like bitcoin).  This keeps the standard form small, just like bitcoin but also allows for other signature algorithms.

## Addresses

Internally addresses are 160-bit (20-byte) AddressSpecHashes.  For ease of use and error detection, they are translated into duck32 form for users.  Duck32 is very similar to bech32.  It uses the same base 32 character encoding as bech32 with 5 bytes of checksum.  It also uses the human readable part of the address as a hash component for the checksum.

Example: snow:62xxv0j0wjwuw5satv5nq89pw7eawpmyu6wyalgd

For details see [Duck32.java](https://github.com/snowblossomcoin/snowblossom/blob/master/src/Duck32.java)

## Dynamic Difficulty

Snowblossom calculates a new difficulty not only with each block, but as time goes on
from the last block the difficulty adjusts.  This means it should quickly and smoothly
adjust for changes in mining power.

Internally, difficulty is expressed as a 8-byte target, which the first 8 bytes of an acceptable block hash must be less than.  For user view, difficulty is expressed as a floating point number.  2^diff is the expected number of hashes required to mine a block.  So difficulty 25.0 is twice as hard as 24.0.

## PoW Function

Snowblossom uses a Proof-of-Work (PoW) function that uses a large deterministically generated
file as part of the calculation.  This means that mining will be IO limited.

This is done by having the miners reference large deterministic Snow Fields (more on them below) that have a known merkle root hash.

Roughly the algorithm is as follows:
* Hash normal block header things (prev block hash, transaction merkle root, utxo merkle root, timestamp), call that 'context'
* Repeat 6 times:
  * Use the current 'context hash' to pick index into snow field, read that 16 byte chunk
  * Combine the data from the snow field and current context to make new context
* Final context hash is block hash (checked against target).

The miner also includes a merkle proof that the read 16-byte chunk is actually part of the snow field.  Verification
is fast and does not require the snow fields since the merkle root of each field is known.

## Snow Fields

### Generation

### Snow storms


