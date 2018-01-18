As a standard for identification in the protocol, the peers rely on a self-sovereign identity approach. Individuals use their ERC20 wallet to set up and control their own identity smart contracts. Organization's identities are set up and controlled by one or multiple individual's identities. Each identity contains the controller(s) address(es) and the hash for a encrypted Merkle Tree stored on the IPFS. The identities are subject to attestations that may increase trust on their profiles.

### Data Structure
The financial identity data is granularly organized using a variation of a Merkle Tree. In this kind of tree, each content (data) is written to the leaves of the tree. The parent node of each leaf is represented by the leaf data hash, while the other non-leaf nodes are represented by a hash of their children hashes. In our case, we do not store the data into the trees. Therefore, the leaf node contains the data IPFS hash, that is, the location of the data in the IPFS.

## Storage
When setting up their identities using the Swapy Financial ID D'App, the users' data is indexed in a Merkle Tree, encrypted and stored on the smartphone and at the IPFS by default. The tree IPFS hash (location of the tree on the IPFS) is written to the identity smart contract (encrypted). Only the identity owner is able to decrypt the Merkle Tree hash to retrieve the encrypted data structure from the IPFS.

## Attestation
