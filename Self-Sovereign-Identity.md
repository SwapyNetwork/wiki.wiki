As a standard for identification in the protocol, the peers rely on a self-sovereign identity approach. Individuals use their ERC20 wallet to set up and control their own identity smart contracts. Organization's identities are set up and controlled by one or multiple individual's identities. Each identity contains the controller(s) address(es) and the location of the Merkle Tree that represents the identity's data. The identities are subject to attestations that may increase trust on their profiles.

Let's define some terms we will use further, so you can use as a reference to understand the details:

* **Content**: A granular piece of data that composes a financial identity.
* **Location**: The data/content address. IPFS location is represented by the data/content hash.
* **Hash**: A fingerprint of the data or content.

# Data Structure
The financial identity data is granularly organized using a variation of a Merkle Tree. In this kind of tree, each content is written to the leaves of the tree. The parent node of each leaf is represented by the leaf's content hash, while the other non-leaf nodes are represented by a hash of their direct children hashes. In our case, we do not store the contents into the tree. If we did, to access one single leaf it would be needed to download the full tree, causing unnecessary network traffic. Therefore, the leaf node of our tree contains only the leaf content's location (e.g. IPFS hash) into the storage. It results in a much lighter tree, favoring granular data access. See below an example tree in which the leaves are represented by square nodes:

![Merkle Tree-like data structure](https://raw.githubusercontent.com/SwapyNetwork/wiki/master/images/tree.png)

# Storage
Instead of keeping the data into the Merkle Tree leaves, we separate the structure from the actual contents. We propose the use of the IPFS to store both parts encrypted. Into the Ethereum identity smart contract, we only write the encrypted Merkle Tree-like structure location (IPFS tree hash) into the IPFS. Since we store neither the data nor the tree structure inside the Ethereum blockchain, the gas cost to set up an identity is minimal. Yet, the location of an object stored into the IPFS is represented by its hash and can be organized as an IPFS DAG (implementation underway on the IPFS javascript library). Therefore, the location (tree hash) stored into the blockchain is enough to check the tree integrity. The tree by itself, holding the IPFS contents location (content hash) into its leaves is also enough to verify the whole financial identity integrity.

### Why separating the content and the tree?
Considering that one of the goals of Swapy identity is to provide granular access to data, if the tree stores also the contents, every data access would download the whole financial identity. It would lead to unnecessary network traffic and bandwidth consumption. Separating the tree and the contents allow ones to download just a light structure and then picking up the desired content's locations to access them.

# Decentralized Application
Swapy Financial ID is a decentralized app wallet for you to create your self-sovereign financial identity. You can create a new wallet to control your identity or import an already existing one. Also, through Swapy Financial ID you can save a copy of your data directly into your phone. See the [Swapy Financial ID wiki page](https://github.com/SwapyNetwork/wiki/wiki/Swapy-Financial-ID) for more details.