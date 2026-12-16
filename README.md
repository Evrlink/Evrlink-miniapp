# Evrlink Cards

**Send greeting cards that last forever, minted as NFTs on Base.**

Live: [evrlinkapp.com](https://www.evrlinkapp.com)

## What it does

A Base mini app for sending greeting cards. Pick a card, write your message, and send it to a friend by their Basename. Each card is minted to them as an NFT on Base. Senders and receivers each have a view of cards sent and received.

## Stack

- Next.js, React, Coinbase OnchainKit, Base Account
- Paymaster for gasless minting
- Basename lookup for sending by name
- Pinata (IPFS) for card images and metadata
- Solidity smart contract (`contracts/GreetingCardNFT.sol`)
