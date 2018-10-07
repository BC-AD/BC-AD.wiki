# How to interact with the B.C. - A.D smart contract.

## Addresses
* Registry 0x599e30594d75a67c1899e0eaa167072e3f3ec610
* Reputation 0xd602148db5a817b4b30aa46fd75f23c298524b10
* Asset 0x84d31db01c9f92da6fdcb661e4484710c00937dd
* Owner (of all of them) 0x56505d8473692615134ab40c38488f030ef4b093
* Kovan Private Key 0x56505d8473692615134AB40C38488f030eF4b093

## Step 1

* You need to use my private key to masquerade as me on the testnet.
* You need to add new addresses to the registry so that there are people who can own, sell, and be verifiers. This is done with the Registry's ``createNewuser(string url, address user)`` method.

These users have been created
* User 1 - 0xCd4473A15D8C97eb25abDcEad68950ead14F0068
* User 2 - 0x006Daa4467d7A54b9eE769E56A015C0797d9b6fC
* User 3 - 0x3886a3a8257D724ad922bc9AD11B6356369B7843
* User 4 - 0x84Ee47bBc4168745a0eD45dE92Fe3E5F33205b2B
* User 5 - 0x9738411DB62B53d2fF8FB92b1Da4797e2e1ab1A0

Once again: You can use them as verifiers, buyers, or sellers.

## Step 2

To register a new asset simply call ```function createNewAsset(string name)``` on the asset contract. It will return the ID of the asset. Make sure to store that so you can refer back to your new asset.

## Step 3

To add verifiers that will upvote a verifier's reputation and to refute a verifier's signature of authenticity do the following
* To add a verifier call the Asset contract's ```addVerifier(uint assetId, address verifier)```
* To refute a verification (this will downvote each verifier that is on the asset) call the Asset contract's ```refuteVerification(uint assetId)

Other operations

* To sell and item call the Asset contact's ```moveAsset(uint assetId, address to)```
* To view the signers on an asset call ```getVerifiersForAsset(uint assetId)``` (this return the addresses, not signatures)
* To view an address' reputation call the Reputation contract's ```getReputation(address user)```


