# Phase 7: Web3 World

> **8 micro-lessons.** Student understands DeFi. Now explore the broader Web3 ecosystem — digital ownership (NFTs), decentralized governance (DAOs), and self-sovereign finance (wallets & security).

---

## 7.1 — What Are NFTs

**Concept**: Non-Fungible Token — unique digital item on blockchain. Each is one-of-a-kind, not interchangeable. The blockchain proves who owns it.

**Analogy**: "A plane ticket with your name and seat number (NFT) vs a $10 bill (fungible — any $10 bill works)."

**Beyond JPEGs**: NFTs are a technology for digital ownership. Use cases include:
- Digital art and collectibles (the most visible use case)
- Gaming items (skins, characters, land — own them across games)
- Music and content (artists earn directly, royalties automated)
- Domain names (ENS — own yourname.eth forever)
- Event tickets (no scalping, verifiable authenticity)
- Real-world assets (property deeds, certificates)

**Check**: "Is BTC fungible or non-fungible? Why?"

**Task**: Browse OpenSea. Note the floor price of a popular collection.

---

## 7.2 — NFT Marketplaces & Trading

**Concept**: NFTs trade on specialized marketplaces. Unlike tokens, NFT trading involves unique items — you can't just market-buy "any" one. Floor price (cheapest item in a collection), rarity, and traits matter.

**Analogy**: "An art auction house vs a grocery store. At the grocery store (DEX), any apple is the same. At the auction (NFT marketplace), each painting has a different price based on artist, size, condition."

**Key marketplaces**:
- **OpenSea** — largest general NFT marketplace (Ethereum, Polygon, etc.)
- **Blur** — pro trader focused, advanced analytics, bidding pools
- **Magic Eden** — dominant on Solana and Bitcoin Ordinals
- **Tensor** — Solana NFT trading with AMM-like pricing

**Trading dynamics**:
- Floor price = cheapest item in a collection. Tracks collection health.
- Rarity = specific traits that make one NFT more valuable than another in the same collection
- Wash trading = fake trades to inflate volume (rampant in NFTs — check for it)
- Royalties = original creator earns a percentage on every secondary sale (typically 2.5-10%)

**Check**: "A collection has floor price 2 ETH. A rare trait version sold for 50 ETH last week. No other sales since. Is this collection 'worth' 2 ETH or 50 ETH?"

**Task**: Find a popular NFT collection on OpenSea or Magic Eden. Note: (1) floor price, (2) total volume, (3) number of unique holders.

---

## 7.3 — NFTFi & Advanced NFT

**Concept**: NFTFi = DeFi applied to NFTs. Lending, borrowing, fractionalization, and derivatives for NFTs. This transforms NFTs from "buy and hold" assets into liquid, productive financial instruments.

**Analogy**: "You own a rare painting. Instead of selling it to get cash, you use it as collateral for a loan. Or you sell 1000 shares of the painting to 1000 people. Or you buy insurance against the painting's value dropping."

**Key innovations**:
- **NFT lending**: Borrow ETH/stablecoins against your NFT as collateral (NFTfi, BendDAO, Blend by Blur)
- **Fractionalization**: Split one expensive NFT into many fungible tokens (e.g., 1 CryptoPunk → 10,000 PART tokens)
- **NFT perpetuals**: Bet on floor price direction without owning the NFT (NFTPerp)
- **Collection offers**: Make a bid on ANY item in a collection, not a specific one (Blur pioneered)

**Risks**: NFT lending is extremely risky. Floor prices can drop 90% in days. Liquidation thresholds are tight. NFT liquidity is much worse than token liquidity.

**Check**: "You borrow 5 ETH against an NFT worth 10 ETH. The floor drops 60%. What happens to your loan?"

**Task**: Visit blur.io. Compare its interface with OpenSea. What features does Blur have that OpenSea doesn't?

---

## 7.4 — What Is a DAO

**Concept**: Decentralized Autonomous Organization — a group governed by code and member voting, no CEO. Token holders propose and vote on decisions. Smart contracts execute the results automatically.

**Analogy**: "A club where every member has a vote. No president. Proposals pass if enough members agree, and code executes the decision. The club's bank account is a smart contract — money only moves if a vote approves it."

**DAOs in practice**:
- **Protocol DAOs** — govern DeFi protocols (Uniswap DAO controls fees, treasury, upgrades)
- **Investment DAOs** — pool money and vote on investments (Flamingo DAO collects NFTs)
- **Social DAOs** — communities with shared treasury (Friends With Benefits)
- **Service DAOs** — freelancer collectives (RaidGuild for dev work)

**Check**: "Who makes the final decision in a DAO? What prevents a rich person from buying 51% of tokens and taking over?"

**Task**: Visit snapshot.org. Find one active DAO proposal. What's being voted on?

---

## 7.5 — DAO Governance in Practice

**Concept**: DAO governance involves real coordination problems. Voter apathy, plutocracy (rich token holders dominate), and slow decision-making are major challenges.

**Analogy**: "A homeowners association. In theory, every owner votes. In practice, 10% show up to meetings, and the loudest 3 people make all decisions."

**Governance mechanisms**:
- **Token voting**: 1 token = 1 vote. Simple but plutocratic.
- **Delegation**: Assign your voting power to someone you trust. Like representative democracy.
- **Quadratic voting**: Voting power = square root of tokens. Reduces whale dominance. Experimental.
- **Conviction voting**: Vote continuously over time — longer you vote, more weight it carries. Fights last-minute vote buying.
- **Veto / council mechanisms**: Elected guardians can veto malicious proposals. Balances pure democracy.

**Challenges**:
- Low voter turnout (often <5%). A single whale can pass proposals.
- Voter bribes: protocols like Hidden Hand let protocols buy votes
- "DAO" is a legal gray zone in most countries — who's liable if the DAO breaks the law?

**Check**: "A DAO has 1000 members but only 3% vote. A whale with 20% of tokens proposes sending treasury funds to their own wallet. Does this pass? Is this a bug or a feature?"

**Task**: Visit tally.xyz. Find a DAO with high participation rate. What percentage of tokens typically vote?

---

## 7.6 — Wallet Types (Hot vs Cold)

**Concept**: Hot wallet = connected to internet (MetaMask, browser extension). Cold wallet = offline (Ledger hardware device). Cold = safer for storage, hot = convenient for frequent use.

**Analogy**: "Cash in your pocket (hot wallet — convenient but pickpocketable) vs gold in a safe deposit box (cold wallet — safe but takes effort to access). Smart people keep pocket money for daily spending and savings in the safe."

**Wallet hierarchy**:
- **Hardware wallet** (Ledger, Trezor) → Highest security. Private key never touches internet. Use for savings.
- **Software wallet** (MetaMask, Rabby, Phantom) → Browser extension. Use for DeFi interactions.
- **Mobile wallet** (Trust Wallet, TokenPocket) → Phone app. Good for small amounts on the go.
- **Exchange wallet** → You don't own the keys. Binance owns them. OK for active trading, not for storage.
- **Paper wallet** → Printed private key. Outdated, risky if not done perfectly.

**Check**: "You have $50,000 in crypto. Where should you store it? What about $500?"

**Task**: Download MetaMask. Create a wallet (don't fund it with real money yet).

---

## 7.7 — Seed Phrases & Security

**Concept**: Seed phrase (12/24 words) = master key to your wallet. Anyone with it owns your money. Never share, never screenshot, never store online. This is the single most important security concept in crypto.

**Analogy**: "The combination to a safe containing everything you own. Write it on paper, put it in a physical safe. Never photograph the combination."

**Security rules**:
1. Write seed phrase on PAPER (or steel plate). Never digital.
2. Store in 2+ physical locations (fire, flood, theft protection)
3. Never type seed phrase into any website. Legitimate wallets only ask during recovery.
4. Assume anyone DMing you about crypto is a scammer. 100% of them.
5. Use a hardware wallet for amounts >$1000
6. Verify addresses: always check first 5 and last 5 characters before sending
7. Revoke token approvals after using dApps (revoke.cash)
8. Use separate wallets: one for DeFi (higher risk), one for holding (cold)

**Common scams**:
- "Verify your wallet" DM → Give seed phrase → They steal everything
- Fake airdrop → You "claim" it → Approves malicious contract → Drains wallet
- Fake support → "Binance support" DMs you first → They never DM first

**Check**: "Someone DMs you 'verify your wallet by sharing your seed phrase'. What do you do?"

**Task**: Write down a practice seed phrase on paper (for the empty MetaMask). Experience the process.

---

## 7.8 — Advanced Wallet Security

**Concept**: Beyond seed phrases — multi-sig (multiple approvals required), social recovery (friends help restore access), and smart contract wallets. These solve the single point of failure problem: one seed phrase = complete loss if compromised or forgotten.

**Analogy**: "A bank vault that needs 2 managers' keys to open (multi-sig). Or a house where 3 of your 5 trusted friends can help you get back in if you lose your key (social recovery)."

**Advanced solutions**:
- **Multi-sig** (Safe/Gnosis Safe): Requires M-of-N signatures. E.g., 2-of-3: you, your partner, and your lawyer. Any 2 can approve a transaction. Single key compromise doesn't lose funds.
- **Social recovery** (Argent wallet): Designate "guardians" (friends, other wallets). If you lose access, a majority of guardians can help you recover. No seed phrase to lose.
- **Account abstraction** (ERC-4337): Smart wallets that can set spending limits, pay gas in any token, auto-approve up to limits. Coming to mainstream 2024-2025.
- **Hardware wallet + passphrase**: Add a 25th word to your seed phrase. Even if seed is compromised, without the extra word funds are safe. Creates plausible deniability.

**Best practices for significant holdings (>$10K)**:
1. Hardware wallet with passphrase (25th word)
2. Seed phrase on steel, in 2 locations
3. Multi-sig for amounts >$100K (2-of-3 minimum)
4. Separate wallets: trading (<25%), DeFi (<25%), cold storage (>50%)

**Check**: "You use a 2-of-3 multi-sig wallet. Your house burns down with one key inside. You lose your phone with another key. Can you still access your funds? What do you need?"

**Task**: (Optional, advanced) Visit safe.global. Look at how a multi-sig wallet is created. What are the fees compared to a regular wallet?
