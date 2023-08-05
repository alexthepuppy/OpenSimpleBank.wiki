This is my road map for the project, and what I intend to do at various stages. This is mostly here for my benefit, honestly, to keep me on track. I don't *promise* any features I list.

### Stage 1 - Dirt
I want a single node, working all on it's lonesome, to do the most basic of banking functionality. 
- Users should be able to create, delete, and login to their account.
- Users should be able to create, delete, view, and manage their wallets.
- An authorised user should be able to transfer funds from their wallet to somebody else's (or their own)

### Stage 2 - Cobblestone
At this point, I want to start adding more advanced functionality into the system, and developing OAuth2 and REST API. The framework for the distrobuted system should start to be laid down, even if it can't yet connect to other nodes offically.
- It should be possible for, at least the node admin, creation of *Fiscal Authorities* - these entities are who own a currency, and should have an RSA key for the CA functionality, so that banks may be given children certificates to validate transactions
- It should be possible for, at least the node admin, creation of *Banks*. Any *Fiscal Authority* can act as a bank, but to opposite is __not__ true. A *Bank* is the manager of wallets for users. A *Bank* can work with several *Fiscal Authorities*, not just one.
- All wallets should now be managed by a *Bank*, and can hold a single currency.
- Transactions should ensure that the *wallet supports the currency* before sending a transaction (or at least before marking it as posted), since not all wallets may support your currency.

### Stage 3 - Stone
This is the last major update I plan before adding multi-nodal support. The idea for this update is to add market support, to allow trading of items and currencies.
- Similar to a *Fiscal Authority*, a new entity called a *Token Authority* should be added. This new entity controls tokens, representations of in-game assets (for my Minecraft example, perhaps an enchanted sword). These can be thought of similar to NFTs, if you must.
- It should be possible for (while I recomend anyone, this is up to the node admin) authorised users to create marketplaces. The owner of a market can select which *Fiscal Authority* to accept (or specify a *Bank*, but this selection includes their children), which *Token Authorities* to accept tokens from, fees that must be paid out to them, and other such configurations. 

### Stage 4 - Iron
Now that basic functionality is in place, I want to address the issue of "Not everyone may trust you as banker". It is at this point, I'd like other nodes to be able to interact. The idea is to create *Universes* and *Bubbles*. A *Universe* is just a list of peers to communicate too.
- Multiple nodes should support communicating with each other via the RESTful API.
- Every node now exists within a *Bubble* - this space is the "owner" of the wallets, users, and the authorities.
- Nodes may now create or join *Universes*, a universe is a list of other nodes to sync with. *Universes* should either be public or private, with the owner being able to configure these settings.
- Every *Bubble* should have a root certificate, which will be used to author all identities for children. If a node has a certificate by the *Bubble*'s CA key, it will be accepted for replicating data to other nodes.