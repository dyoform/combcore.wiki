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
Combbase
* Functional
* Rate
* Wasted COMB

Keys
* Functional
* Quantum resistance

Transaction
* Functional
* Double spends

Signature Algorithm
* Functional
* Analysis

Stacks
* Functional
* Uses

Deciders
* Functional
* Confusion + Storage

Merkle Segments
* Functional
* Uses

Mining
* Methods + Analysis

Future
* P2P
* BTC/COMB trades
* Auctions

Problems/Solutions
* Scaling
* Sharing coin history