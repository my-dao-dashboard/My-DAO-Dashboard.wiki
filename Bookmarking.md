**Goal:** Provide a list for all person's daos. This serves a problem of person switching between different daos.

**Value:**
Provide a user with bookmarks for her DAOs, so that she does not have to remember where she participates. Provide with effective way to query information regarding DAOs, however they were instantiated.

**Outcome:**
- MyDAODashboard that displays all the daos for person
    - Person is identified by MetaMask, WalletConnect, Gnosis Safe, Fortmatic, Portis, and probably Tor.us
    - List of all the personal addresses are stored through 3Box
    - Links go to Aragon client DAO page
- Public and documented Daoscan API
    - [GraphQL Schema](https://github.com/my-dao-dashboard/daoscan/blob/master/data/schema.graphql)

**Not Doing:**
- Marking which wallet is owned by "main" one.