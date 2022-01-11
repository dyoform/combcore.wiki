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

**Stacks** are the simplest construct but serve a few uses. They have a destination address, an amount in NATs to send to the destination, and a change address where leftover COMB is sent once the destination is funded. COMB sent to a stack is held until it can fully fund the destination, after which it will trigger and the destination will be funded, any further/remaining COMB is sent to the change address. By setting the amount to 0 it can serve as a "stealth address", meaning all COMB sent to the stack is just redirected to the change address. Additionally many addresses can be funded simultaneously by constructing a huge stack of stacks then sending COMB to the top stack.

**Merkle Segments** route COMB to one of up to 65536 different addresses, the specific address is decided by a Decider. Any COMB sent to a Merkle Segment stays there until a decision is made, after which it behaves similar to a Transaction.

**Deciders** are like small Keys, however their sole purpose is to sign a 16 bit number. Merkle Segments are constructed with a specific Decider, which will decide the address the COMB is routed to.

**Multilevel Merkle Segments** are simply many Merkle Segments stacked on top of each other. With this construct, an unlimited number of possible destinations can be specified.

**Contracts** are a sort of meta Construct, they are templates for how to make Merkle Segments with certain properties. Natasha's original implementation has two built-in contracts: Trade contracts and Amount-Decided-Later contracts.

# Technical

This is an attempt at a complete elaboration on Haircomb, the code linked is mostly from [libcomb](https://github.com/dyoform/libcomb/), a refactor of Natasha's original code ([combfullui](https://github.com/natasha-otomoski/combfullui)) into a library. Implementation details will be skipped since they are overdue for a change (just try read combfullui for yourself). I have also included my own ideas about a simpler way to view the Haircomb system (Constructs etc), these are accurate to how the system functions but don't read the code expecting to find such nice abstractions (until I rewrite libcomb).

Data is concatenated often in Haircomb so for these docs `{A,B}` means concatenate `A` and `B`. For example `{0xFF, 0xABCD, 0x01} == {0xFF, 0xAB, 0xCD, 0x01}`.

Chain hashing is what secures Haircomb and is denoted as `sha256(data)^x` which is data hashed in a chain x times. For example  `sha256(data)^3 == sha256(sha256(sha256(data)))`.

Every instance of a Construct can be uniquely identified by a 32 byte ID, though only some will work as an address for that Construct (for example sending COMB to a Decider makes no sense). Constructs that redirect COMB can be thought of as "inactive" or "active", some need certain commits in order to activate (Transactions, Merkle Trees), some need a minimum amount of COMB (Stacks). Constructs can also be "triggered" by commits that it specifies, which will cause the Construct to reevaluate its status. These triggers include all the required commits but could be unrelated, for example a Key could place triggers to watch for unknown spends or a Decider could place triggers to watch for decisions. 

## Commits & Combbase
Every previously unseen [P2WSH](https://en.bitcoin.it/wiki/BIP_0142) vout is a commit. In a BTC block this corresponds to a vout with a 34 byte ScriptPubKey with the hex prefix `0020`. `00` being OP_ZERO and `20` being a 32 byte push operation. The remaining 32 bytes of data is the commit. See `btc_parse_block` in [btc.go](https://github.com/dyoform/combcore/blob/master/btc.go). Haircomb will store every commit in its commit set, this is the only information Haircomb knows about the wider network. Currently the complete set is ~500mb to 1gb and is stored in the commit database. The only thing that can remove commits are reorgs, any code written around Haircomb should keep this in mind.

Commits have the following schema, sometimes the order/height is implicit (for example when in a block).
```go
type Commit struct {
    commit [32]byte
    tag struct {
        height uint64
        order  uint32
    }
}
```

Committing data has a specific meaning, first you compute the 32 byte commit value or simply 'commit' by: `commit = sha256({sha256(whitepaper), data})`. See `commit` in [commitment.go](https://github.com/dyoform/libcomb/blob/master/commitment.go). Then that commit value is put onto the BTC chain via a P2WSH vout, which will end up in the commit set once the block is mined.

Haircomb will give the Combbase reward to the first commit in each block, the amount of COMB is determined by `Coinbase` in [coinbase.go](https://github.com/dyoform/libcomb/blob/master/coinbase.go). Which also determines that 12423823.18141419 COMB is the theoretical maximum supply.

All COMB awarded before Block 481824 is burned, as block 481824 activates segwit. All COMB awarded before block 601002 is useless, since claiming is impossible as the whitepaper contains the Block 601002 blockhash. Because of this Haircomb will only consider blocks after Block 481823.

To actually claim the COMB in a Combbase commit you must provide an address such that `commit(address) == commit`, then the COMB in `commit` will be transferred to `address`. This means to claim to an address you must commit it + the commit must be first in its block.

Transactions are usually ordered by fee, specifically sats/vbyte. This is because Bitcoin Core orders transactions this way in its `getblocktemplate` RPC command. The specific source is `BlockAssembler::addPackageTxs` in [miner.cpp](https://github.com/bitcoin/bitcoin/blob/master/src/node/miner.cpp).

Currently Haircomb will just check if a Combase exists on an address as it comes across them. However viewing a Combbase as a Construct makes alot of sense. The only data it needs is the address (ID would be `commit(address)`)
```go
type Combase struct {
    address [32]byte
}
```
Which is activated by the commit `commit(address)` and would redirect the funds from `commit` into `address`. This would however introduce new behaviour when the commit is not a Combbase, it would mean `commit(address)` and `address` are both functional addresses for `address` (like a stealth address).

## Keys
A Key consists of a Public and Private key. The Public key is also the ID and address, being where the Keys COMB is stored. The Private key is only used to sign a Transaction and compute the Public Key, after which it can be discarded if necessary (it never needs to be revealed).

A Private key is a set of 21 random 32 byte numbers, the Public key is each number of the Private key hashed in a chain 59213 times, then the tips of the chains are concatenated and hashed. `public = sha256({tip_1, tip_2, ..., tip_21})`, `tip_i = sha256(private_i)^59213`. See `wallet_compute_public_key` and `wallet_generate_key` in [wallet.go](https://github.com/dyoform/libcomb/blob/master/wallet.go).

Hash chains have the property that anyone can continue hashing a chain given a value in the chain, however only the private key holder can compute values earlier in the chain. Sometimes the Hash chains are called legs, so a Key has 21 legs.

![Key Diagram](https://github.com/dyoform/combcore/blob/master/docs/key.png)

Keys are stored as `/wallet/data/{private_1, private_2, ... private_21}` like shown in the diagram, the public key is recomputed when the Key is loaded.

Unsurprisingly the schema for a Key is just the Private Key and optionally the Public Key (it's expensive to keep calculating).
```go
type Key struct {
    Public  [32]byte
    Private [21][32]byte
}
```


## Signing
Signing works by "cutting" each of the 21 legs of a Key at specific locations (one location for each leg), the set of locations is unique to the 32 byte value being signed. The 0th location in a leg is the Private key for that leg, the 59213th location is the tip. The sum of the locations is 59213 which is the length of one leg. The signature is then the value in the hash chain at each location.

What this means is that given one Signature, **no other valid Signature can be computed**. Since only later locations in the chain can be computed from the signature, the sum of the locations of any attempted forgery would be larger than 59213 (invalid signature), to counteract this effect the forger would have to compute values earlier in the hash chain. Requiring either: knowledge of the private key or performing a preimage attack on SHA256 (conjectured to not be possible even theoretically with Quantum Computers).

However, given two (or more) Signatures from the same Key, it is trivial to compute new valid signatures. In fact the number of possible forged signatures is the product of differences between the two Signature location sets, `product(abs(location1_i -location2_i)) over i`. This is why it is a ONE TIME signature scheme, if you value the COMB in your Key then **never sign more than once**.

Verifying a Signature is simply recovering the signers Public Key with the location set `tip_i = sha256(signature_i)^(59213-location_i)` then `public = sha256({tip_1, tip_2, ..., tip_21})`. Additionally the location set does not need to be stored, it can be recalculated on demand from the value that was signed.

A good question to ask is "how does Haircomb actually compute the location set?". Its magic. The problem can be described in proper terms as finding the `nth weak k-composition of x`, with `k` being 21 and `x` being 59213. Natasha derives 21 and 59213 in the whitepaper with what she calls the "cryptographic beta function" such that the total number of compositions is larger than `2^256`. I have validated that her function is equivalent to `1/(x beta(x, k))` or `nCr(x+k-1, x)`, and the [literature](https://en.wikipedia.org/wiki/Composition_(combinatorics)#Number_of_compositions) tells me that the number of `weak k-compositions of x` is `nCr(x+k-1, x)`, so it all checks out. By looking at how the algorithm works we can see the only possibility of having a signature collision is by running out of compositions. Computing `nCr(59213+21-1, 59213)-2^256` shows there are more than `2^243` extra compositions, so I believe the signature algorithm is cryptographically sound (more investigation needs to be done however).

See [cutwhere.go](https://github.com/dyoform/libcomb/blob/master/cutwhere.go) or a simpler example [here](https://gist.github.com/dyoform/333bdbd242b4c2e942330fdbad7ea7de).

## Transactions
The above section details Signing in general, however in Haircomb the only thing a Key ever signs is a Transaction. A Transaction is uniquely identified by its ID which is `sha256({source, destination})`, this is the value that is signed. Because Haircomb uses a one-time signature each Key can only be spent once, so a Transaction is a permanent redirection of funds from the source to the destination. Obviously users often don't want to send all their COMB which is where Stacks come in (the next section).
![Transaction Diagram](https://github.com/dyoform/combcore/blob/master/docs/transaction.png)
Verifying a Transaction is simple: compute the ID, cut the Key with the ID to get the location set, recover the Public Key with the Signature and location set, then ensure that the recovered Public Key is equal to the source of the Transaction.

Then when activating a Transaction each of the Signatures must be committed. Also each of the values after the Signature in the Hash chain (light blue) is checked against the commit set, if the Signature commits are all older than any other commit on the leg then its safe to activate, otherwise there is an older Transaction that already spends the Key. As a side effect, committing any part of a Signature marks the Key as spent, making the COMB inaccessible until the rest of the Signature is committed.

It should also be noted that (to my annoyance) the locations are inverted in Haircomb, so you sign with `59213-location_i` and you recover with `location_i`, this makes no difference to anything but it will be incompatible if you implement it wrong.

```go
type Transaction struct {
    Source      [32]byte
    Destination [32]byte
    Signature   [21][32]byte
}
```

See `wallet_sign_transaction` in [wallet.go](https://github.com/dyoform/libcomb/blob/master/wallet.go) and `transaction_load` in [transaction.go](https://github.com/dyoform/libcomb/blob/master/transaction.go).

## Stacks
Stacks split the COMB sent to them between two addresses: `destination` and `change`. Once the Stack has received `sum` NATs it will trigger, sending `sum` NATs to `destination` and any remaining/future COMB to `change`. The address for a Stack is `sha256({destination, sum, change})` and the schema is:

```go
type Stack struct {
    Destination [32]byte
    Sum         uint64
    Change      [32]byte
}
```

Stacks are the only Construct which allow the user to specify *how much* COMB gets sent to an address and also the only construct with more than 1 output. This makes them quite annoying edge cases to deal with, however they are vital for Haircomb to function like a regular currency.

A simple example is if `A` has 3000 NATs and wants to pay 1000 NATs to `B`, first `A` would create a key `A'` to recieve change, then `A` would create a Transaction to the Stack `{B,1000,A'}`, this will send 1000 NATs to `B` and `A'` would be sent 2000 NATs as change. Should `A` be sent more COMB in the future it will be redirected to the Stack via the Transaction and then to `A'` as change.

If `sum` is set to `0` then the Stack will immediately redirect all funds to `change`. This allows the creation of Stealth Addresses by putting garbage data as the `destination` and then setting `change` to your main address: `{0x0,0,B}`, `{0x1,0,B}`, `{0xDEADBEEF,0,B}`, etc. All those Stacks will redirect their funds to `B`, so `A` could be given a Stealth address to send the 1000 NATs to and it would have no clue about the main address `B`.

Stacks also allow multiple addresses to be paid with a single Transaction by setting the `change` address to another Stack. For example if `A` wanted to pay `X`, `Y` and `Z` each 1000, 2000, and 3000 NATs respectively then the following Multipay Stack can be created:

```
sX = {X, 1000, sY}
sY = {Y, 2000, sZ}
sZ = {Z, 3000, A'}
```

Then `A` simply creates a transaction to `sX` to pay out to the three recipients (and to `A'`, `A`'s change address). For clarity I left out the distinction between a Stack and a Stack address, to be more specific: `sX = {X, 1000, sha256(sY)}, ...` then `A` transacts to `sha256(sX)`.

![Stack Diagram](https://github.com/dyoform/combcore/blob/master/docs/stack.png)

Stacks don't require any commits to function which allows Haircomb to easily outscale BTC in huge multipay scenarios. However they *are* still stored off-chain, anyone spending the funds from Multipay Stack must store every previous Stack at a minimum (as well as `A`'s history in the example above).

A theoretical attack on Haircomb is to create a Stack such that it has a specific address, this would allow an attacker to double spend or steal COMB in any address. A weaker variant would be to create two Stacks that have the same address but different change addresses, which would allow a double spend. Both would require a working attack on sha256, so sleep safe.

See the methods in [stack.go](https://github.com/dyoform/libcomb/blob/master/stack.go).

## Deciders
Deciders are exactly like Keys except smaller. They sign a 16 bit number with 2 chains of length 65535 (since `nCr(x+k-1, x) = 2^16 for x = 65535, k = 2`, see Signing). And yes 2 chains are required, since with only 1 chain we cannot reliably find double spends (or double decisions in this case). Unlike Keys however, Deciders have a bunch of different terminology, the Signature is called a Long Decider, and the Public key is called the Short Decider (kind of). Multiple Deciders can be chained together to Decide larger numbers. Which is why a Short Decider is defined not only by its Private key, but also by its position in the chain: `sha256({next, tip_0, tip_1})` where `next` is the next Decider in the chain. The last Decider or a Decider that's not in a chain sets `next` to `0`. The same Decider can decide in multiple chains, or even multiple times in the same chain.

Deciders are only used to decide Merkle Segments (detailed in the next section). To create a Merkle Segment the Short Decider is needed, this is essentially the Public key of the Decider and can be given before a decision is made. Once a Long Decider is created and committed it can be used to spend the Merkle Segment. Creating a Long Decider is exactly like signing with a Key except simpler, the cut locations are `m` and `65535-m` where `m` is the Decided value. These locations in the hash chain are then the Long Decider, which both need to be committed to the chain.

![Decider Diagram](https://github.com/dyoform/combcore/blob/master/docs/decider.png)

Verifying a Decision is the same as verifying a Transaction, see Transactions.

```go
type Decider struct {
    Private [2][32]byte
}

type ShortDecider struct {
    Next [32]byte
    Tips [2][32]byte
}

type LongDecider struct {
    Signature [2][32]byte
}
```

Arguably the Short Decider should simply be the Public key/ID since Deciders can decide multiple things at once, however this is incompatible with Merkle Segments (since `short = sha256({next, tip_0, tip_1})` rather than `short = sha256({next, sha256{tip_0, tip_1}})`). So the best we can do is to make `short = {tip_0, tip_1}` (the same length as a Long Decider) which would isolate the "chain of Deciders" concept to Merkle Segments. Additionally Short and Long Deciders are never stored anywhere, this is because Haircomb currently does not store undecided Merkle Segments, placing that burden on the user. Perhaps this Long/Short business should be removed and we can go back to just Signatures and Public keys (boring i know).

## Merkle Segments
Merkle Segments route their COMB to 1 of 2^16 different destinations. These destinations are set when creating the Merkle Segment along with the Decider which will decide which destination is chosen. The possible destinations are hashed into a Merkle Tree, which along with the Decider will uniquely define the Merkle Segment: `address = sha256({short_decider, merkle_root})`.

The address can be computed before any decision is made, which is when the segment would be funded. Haircomb only deals with decided Merkle Segments, as such the set of data that makes up a Merkle Segment is the information required to prove that a specific destination was chosen, making it essentially just a Transaction.

This Construct can be used for multiple purposes, the primary one being to facilitate safe trading via a trusted 3rd party. The procedure to  sell COMB for another currency is as follows: the trusted 3rd party creates a Decider and distributes the Short Decider, both parties construct a Merkle Tree which has a forward address (to the buyer) and a rollback address (back to the seller), they compute the Merkle Segment address with this Merkle Tree, the seller funds the address (trapping the COMB until a decision is made), the buyer sends the seller the agreed amount of the other currency, the 3rd party verifies the seller got their currency and decides the Merkle Segment accordingly (forward or rollback). Obviously this places enormous trust in the 3rd party to decide correctly, or even to decide at all. There is no way for Haircomb to know if the decision was correct, however an incentive for deciding at all might be to pay the 3rd party a COMB fee via another Merkle segment created with the same Decider, this means the 3rd party must decide in order to be paid for their services.

Another use is to decide how much COMB to send a person via a Decider, this can be done by setting the destinations as Stacks all to the same destination but with varying NAT amounts (and obviously a change address you control).

![Merkle Diagram](https://github.com/dyoform/combcore/blob/master/docs/merkle.png)
To prove that a specific Destination was at a specific location in the Merkle Tree a standard Merkle proof can be used. The destination is the Leaf, and the Branches are each location in the tree needed to recover the Merkle root. Then the Long Decider is verified against the Decider tips to check the signature is valid and the destination location was actually signed. The Long Decider must also be committed and be the oldest decision on each leg for the signature to be valid. Finally the Short Decider is recovered then combined with the recovered Merkle root to compute the Merkle segment address. If everything checks out then the COMB is moved from the address to the destination. Trying to modify any of the Merkle Segment data will either invalidate the signature or result in a completely different address being computed (one with no COMB in it).

## Mining
* Methods + Analysis

## Future
* P2P
* BTC/COMB trades
* Auctions

## Problems/Solutions
* Scaling
* Sharing coin history