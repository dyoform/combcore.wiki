# Haircomb
Haircomb is a private post-quantum crypto currency that uses the BTC chain for consensus and could serve as reason to keep the BTC chain secure under the event BTC is destroyed by Quantum computers. Additionally it stores data off-chain, allowing it to far outscale BTC in some cases. It was created by Natasha Otomoski who announced her currency in late 2019 on the [Bitcoin Talk forums](https://bitcointalk.org/index.php?topic=5195815.0). She also released the [Whitepaper](https://github.com/natasha-otomoski/haircomb/blob/master/WhyTheCombOfNatashaOtomoskiHas21Teeth.txt) and her [Implementation](https://github.com/natasha-otomoski/combfullui). I recommend reading these if you are interested in the history of Haircomb.

# Overview
First I need to address the name, its actually named after its *post-quantum one time signature scheme* which sort of resembles a Haircomb if you are insane like Natasha is. This signature scheme has a public and private key, with the private key you can sign a value which can be verified against the public key. Quite standard for a signature scheme. These key pairs serve as the wallets for Haircomb, any COMB in a public key address can be spent by the private key holder. Haircomb addresses are 256 bit values, and any 256 bit value is a valid address.

Haircomb isnt some shitcoin that can be minted on demand, it must be mined. Every block since the dawn of bitcoin is given some COMB at a steadily decreasing rate, a sort of Combbase if you will.
The address that receives this COMB corresponds to the first unique (previously unseen) p2wsh output in the block, as ordered by the BTC miner that created the block. Haircomb actually knows about every unique p2wsh output on the BTC chain. These p2wsh addresses are called commits, they are the only on-chain storage for Haircomb and function as the consensus for the currency. To commit an address you hash it with the Haircomb whitepaper into a new value, then commit that value to the BTC chain. This means Haircomb must know about an address before it can verify if its been committed, which is part of what makes Haircomb a private coin. Additionally, by hashing with the whitepaper any possible premine by Natasha is prevented, since the paper contains the BTC blockhash of when Haircomb was made public. Making a commit in order to be rewarded with the Combbase is called Claiming. Usually the Commit with the highest fee wins the Combbase, since BTC miners will usually place transactions with higher fees first, however its possible for BTC miners to place their own Commit first so they always win. This is called Merged Mining and will incentivize miners if there is a total collapse in BTC price (Quantum computers ruin everything etc).

Each block gives ~1.5 COMB right now, with 1 COMB being made of 100,000,000 NATs. NATs are the smallest subdivision of COMB.

There exists a few other features of Haircomb which make it useful, namely Stacks, Merkle Segments and Deciders. I have come to calling these features "Constructs" along with Keys, Transactions and even Combbases, they are all Constructs. This splits Haircomb into two parts: the Constructs, and the Commits. Constructs are stored off-chain in your wallet, where as Commits are stored on-chain. Some Constructs require certain Commits to exist on-chain in order to activate, these being Transactions and Deciders which both require their signatures to be committed.

**Keys** are created by choosing random random values and hashing them alot. There's actually more to it than that (you would hope), see the technical docs for details.

**Transactions** are more akin to a permanent redirection of funds, if A makes a transaction to B, all current and future COMB sent to A is redirected to B (so A is now useless/spent). Only a Key can make a Transaction (from itself).

**Stacks** are the simplest construct, they have a destination address, an amount in NATs to send to the destination, and a change address where leftover COMB is sent once the destination is funded. COMB sent to a stack it is immediately redirected to either the change or destination address. By setting the amount to 0 it can serve as a "stealth address", meaning all COMB sent to the stack is just redirected to the change address. Additionally many addresses can be funded simultaneously by constructing a huge stack of stacks then sending COMB to the top stack.

**Merkle Segments** route COMB to one of up to 65536 different addresses, the specific address is decided by a Decider. Any COMB sent to a Merkle Segment stays there until a decision is made, after which it behaves similar to a Transaction.

**Deciders** are like small Keys, however their sole purpose is to sign a 16 bit number. Merkle Segments are constructed with a specific Decider, which will decide the address the COMB is routed to.

**Multilevel Merkle Segments** are simply many Merkle Segments stacked on top of each other. With this construct, an unlimited number of possible destinations can be specified.

**Contracts** are a sort of meta Construct, they are templates for how to make Merkle Segments with certain properties. Natasha's original implementation has two built-in contracts: Trade contracts and Amount-Decided-Later contracts.

# Technical
----------------------
## Commits & Combbase
Every previously unseen [P2WSH](https://en.bitcoin.it/wiki/BIP_0142) vout is a commit. In a BTC block this corresponds to a vout with a 34 byte ScriptPubKey with the hex prefix `0020`. `00` being OP_ZERO and `20` being a 32 byte push operation. The remaining 32 bytes of data is the commit. See `btc_parse_block` in [btc.go](https://github.com/dyoform/combcore/blob/master/btc.go). Haircomb will store every commit in its commit set, this is the only information Haircomb knows about the wider network. Currently the complete set is ~500mb to 1gb and is stored in the commit database.

Committing data has a specific meaning, first you compute the 32 byte commit value or simply 'commit' by: `commit = sha256({sha256(whitepaper), data})` where `{A,B}` means concatenate. See `commit` in [commitment.go](https://github.com/dyoform/libcomb/blob/master/commitment.go). Then that commit value is put onto the BTC chain via a P2WSH vout, which will end up in the commit set once the block is mined. The only thing that can remove commits are reorgs, so it's recommended to wait a few blocks after confirmation before sharing private keys.

Haircomb will give the Combbase reward to the first commit in each block, the amount of COMB is determined by `Coinbase` in [coinbase.go](https://github.com/dyoform/libcomb/blob/master/coinbase.go). Which also determines that 12423823.18141419 COMB is the theoretical maximum supply.

All COMB awarded before Block 481824 is burned, as block 481824 activates segwit. All COMB awarded before block 601002 is useless, since claiming is impossible as the whitepaper contains the Block 601002 blockhash. Because of this Haircomb will only consider blocks after Block 481823.

To actually claim the COMB in a Combbase commit you must provide an address such that `commit(address) == commit`, then the COMB in `commit` will be transferred to `address`. This means to claim to an address you must commit it + the commit must be first in its block.

Transactions are usually ordered by fee, specifically sats/vbyte. This is because Bitcoin Core orders transactions this way in its `getblocktemplate` RPC command. The specific source is `BlockAssembler::addPackageTxs` in [miner.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/node/miner.cpp).

## Keys
A private key is a set of 21 random 32 byte numbers, the public key is each private key number hashed 59213 times in a chain, then the tips of the chains are concatenated and hashed. Hash chains have the property that anyone can continue hashing a chain given a value in the chain, however only the private key holder can compute values earlier in the chain.

`public = sha256({tip_1, tip_2, ..., tip_21})`, `tip_i = sha256(private_i)^59213`, where `sha256(data)^x` is data hashed in a chain x times, so `sha256(data)^3 == sha256(sha256(sha256(data)))`.

This construct is stored as `/wallet/data/{private_1, private_2, ... private_21}`, the public key is recomputed when the key is loaded.

![Key Diagram](https://github.com/dyoform/combcore/blob/master/docs/key.png)

## Transaction
![Transaction Diagram](https://github.com/dyoform/combcore/blob/master/docs/transaction.png)

* Functional
* Double spends

## Signature Algorithm
* Functional
* Analysis

## Stacks
![Stack Diagram](https://github.com/dyoform/combcore/blob/master/docs/stack.png)
* Functional
* Uses

## Deciders
* Functional
* Confusion + Storage

## Merkle Segments
* Functional
* Uses

## Mining
* Methods + Analysis

## Future
* P2P
* BTC/COMB trades
* Auctions

## Problems/Solutions
* Scaling
* Sharing coin history