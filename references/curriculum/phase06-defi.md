# Phase 6: DeFi Ecosystem

> **10 micro-lessons.** Student understands trading and derivatives. Now dive into Decentralized Finance — the programmable money layer of crypto. From DEXs to lending, yield farming to liquid staking.

---

## 6.1 — What Is DeFi

**Concept**: Decentralized Finance — financial services (lending, trading, earning) without banks, using smart contracts.

**Analogy**: "A vending machine instead of a store clerk. No human, no manager. Code handles everything automatically."

**Check**: "What replaces the bank teller in DeFi?"

**Task**: None.

---

## 6.2 — DEX and AMM

**Concept**: Decentralized Exchange (e.g., Uniswap) + Automated Market Maker = trades run by code and liquidity pools. No order book, no middleman.

**Analogy**: "A self-service buffet. You put food in (provide liquidity), others take food out (trade), the buffet collects fees."

**How AMM works**: Instead of matching buyers and sellers, an AMM uses a formula (x × y = k) to price assets. Liquidity providers deposit both tokens into a pool. Traders swap against the pool. Price is set mathematically by the ratio of the two tokens.

**Check**: "On Uniswap, who provides the coins that traders swap against?"

**Task**: Visit Uniswap (app.uniswap.org). Observe a trading pair and its pool size.

---

## 6.3 — DEX Deep Dive: Impermanent Loss & Slippage

**Concept**: Providing liquidity isn't risk-free. Two key risks: impermanent loss (you could have made more by just holding) and slippage (large trades move the price against you).

**Impermanent Loss**:
- You deposit $1000 USDC + $1000 ETH into an ETH/USDC pool
- ETH price doubles → the pool rebalances → you now have less ETH and more USDC
- Your total is worth ~$2828 vs $3000 if you just held → you "lost" ~$172
- "Impermanent" because if ETH returns to original price, the loss disappears. But if you withdraw while price is different, the loss becomes permanent.

**Analogy**: "You own 50% of a fruit stand with equal apples and oranges. Orange prices double. Customers buy cheap apples, deposit oranges. Now you own mostly apples — and they missed the orange rally."

**Slippage**: In a small pool, a large buy order pushes price up significantly. You get fewer tokens than expected. Always check "price impact" before swapping.

**Check**: "You provide liquidity to a new token with high volatility. ETH goes 5x. What's your likely outcome vs just holding ETH?"

**Task**: Visit a DEX (Uniswap, PancakeSwap). Find a pool. Check: (1) total liquidity, (2) 24h volume. If volume > 30% of liquidity, that pool has high turnover.

---

## 6.4 — Lending Protocols

**Concept**: Lending protocols (Aave, Compound) let you lend crypto to earn interest or borrow against your crypto as collateral. No credit check — the smart contract handles everything.

**Analogy**: "A pawn shop run by code. You deposit gold, get a loan in cash. If gold price drops too much, the shop sells your gold automatically. If you repay on time, you get your gold back."

**How it works**:
- **Lending**: Deposit USDC → earn variable APY (currently ~3-8%). Rate fluctuates based on utilization.
- **Borrowing**: Deposit ETH as collateral → borrow USDC (usually up to 75% of collateral value)
- **Health factor**: If collateral value drops below threshold → liquidation. Someone repays your loan and takes your collateral at a discount.
- **Overcollateralization**: You must deposit more than you borrow (e.g., deposit $1000 ETH to borrow max $750 USDC)

**Key protocols**: Aave, Compound, Morpho (2024+ — more efficient)

**Check**: "You deposit 1 ETH ($3000) as collateral. The protocol allows 75% loan-to-value. How much USDC can you borrow?"

**Task**: Visit app.aave.com. Look at the current supply and borrow APY for USDC. Which is higher and why?

---

## 6.5 — Yield Farming & Liquidity Mining

**Concept**: Yield farming = deploying capital across DeFi protocols to earn the highest possible returns. Liquidity mining = protocols pay you their native tokens as rewards for providing liquidity, on top of trading fees.

**Analogy**: "Moving your savings between banks every month to chase the highest interest rate. Except in DeFi, the banks also give you their company stock as a bonus."

**How it works**:
1. Provide liquidity to a DEX pool → earn trading fees (~0.3% per trade)
2. Stake the LP tokens → earn additional token rewards (e.g., CRV, UNI, CAKE)
3. The "APY" you see = fees + token rewards. Token rewards can be 100%+ APY... but only if the reward token holds its value.

**Risks**:
- Reward token price crash → your effective APY can turn negative
- Smart contract risk: more protocols = more attack surface
- "Yield farming is the process of earning 20% APY on a token that drops 80%"
- Impermanent loss (see 6.3) compounds with yield risk

**Check**: "A pool shows 200% APY. The reward token drops 90% in value. What's your real return?"

**Task**: Visit defillama.com/yields. Sort by TVL. What protocol has the highest TVL in yield opportunities?

---

## 6.6 — Stablecoins Deep Dive

**Concept**: Stablecoins peg their value to a fiat currency (usually USD). They're the backbone of DeFi — most lending, borrowing, and yield happens in stablecoins. But not all stablecoins are equal.

**Three types**:

| Type | Example | Mechanism | Risk |
|------|---------|-----------|------|
| Fiat-backed | USDC, USDT | Each token backed 1:1 by real dollars in a bank | Centralized — issuer can freeze your funds |
| Crypto-overcollateralized | DAI (MakerDAO) | Deposit $150 ETH → mint $100 DAI. If ETH drops, liquidated. | Decentralized but capital-inefficient |
| Algorithmic | UST (collapsed 2022) | Algorithm maintains peg without full backing | 💀 Death spiral risk. UST went from $1 → $0 in 48 hours. |

**Why this matters**: The 2022 Terra/LUNA collapse ($60B wiped out) showed that algorithmic stablecoins without real backing are extremely dangerous. Since then, the market has consolidated around USDC and USDT. New entrants (Ethena USDe, 2024) use delta-neutral hedging instead of collateral.

**Check**: "DAI requires $150 in ETH to mint $100 in DAI. What happens if ETH drops 40%?"

**Task**: Visit stablecoins on DefiLlama. What's the total stablecoin market cap? Which stablecoin is #1?

---

## 6.7 — What Is Staking

**Concept**: Lock up your coins to help secure the network, earn rewards. Like earning interest at a bank. Only works on Proof-of-Stake chains (Ethereum, Solana, Cardano, etc.).

**Analogy**: "A fixed deposit at a bank. You lock your money for a period, they pay you interest. Here, the blockchain pays you."

**Key details**:
- Ethereum staking: 32 ETH minimum for solo staking, ~3-5% APY
- Staked ETH is locked until withdrawal (post-Shanghai upgrade, withdrawals are now enabled)
- Slashing risk: if your validator misbehaves, you lose staked ETH

**Check**: "What's the main risk of staking compared to just holding?"

**Task**: Find the staking page on Binance. What APY does ETH staking offer?

---

## 6.8 — Liquid Staking

**Concept**: Liquid staking protocols (Lido, Rocket Pool) stake your ETH for you and give you a "receipt token" (stETH, rETH) that you can use elsewhere in DeFi. You earn staking yield AND can use the receipt token as collateral for lending, yield farming, etc.

**Analogy**: "A coat check at a fancy restaurant. You give them your coat (ETH), they give you a ticket (stETH). You can use the ticket to get your coat back, OR you can lend the ticket to someone else while your coat stays safe."

**Why it's huge**: Lido has $30B+ in TVL. Liquid staking solved the capital efficiency problem of traditional staking — your staked ETH isn't idle, it's productive.

**Key players**:
- Lido (stETH) — dominant, ~80% market share
- Rocket Pool (rETH) — more decentralized alternative
- Frax (sfrxETH), Binance (WBETH) — exchange-specific options

**Check**: "You stake 1 ETH through Lido and get 1 stETH. Then you deposit that stETH into Aave as collateral to borrow USDC. How many streams of yield/utility are you getting from that 1 ETH?"

**Task**: Visit lido.fi. Check: (1) current stETH APY, (2) total ETH staked.

---

## 6.9 — DeFi Risks

**Concept**: DeFi offers high returns but comes with unique risks that traditional finance doesn't have. Understanding these is more important than understanding the yield.

**Risk categories**:

| Risk | What It Means | Real Example |
|------|---------------|-------------|
| Smart contract risk | A bug in the code can drain all funds | $600M Ronin Bridge hack (2022) |
| Oracle manipulation | Fake price data → forced liquidations | Mango Markets $116M exploit (2022) |
| Governance attacks | Attacker buys enough tokens to pass malicious proposals | Beanstalk $182M exploit (2022) |
| Rug pulls | Developers take all deposited funds | Countless small DeFi projects |
| Composability risk | Protocol A depends on Protocol B. If B fails, A breaks too. | Euler Finance $200M hack affected 10+ protocols (2023) |
| MEV / frontrunning | Your transaction is seen and exploited before it executes | Every large DEX trade |

**Risk management for DeFi**:
1. Only use audited protocols with battle-tested history (2+ years)
2. Never deposit more than you can afford to lose in a single protocol
3. Diversify across protocols — composability risk means one hack can cascade
4. Insurance exists (Nexus Mutual) but is expensive and limited
5. The highest APY = usually the highest risk. There are no free lunches.

**Check**: "You find a new DeFi protocol offering 1000% APY, launched 3 days ago, no audit. List 3 reasons to stay away."

**Task**: Visit defillama.com/hacks. What was the largest DeFi hack in the last 12 months?

---

## 6.10 — DeFi Aggregators & Composability

**Concept**: Aggregators (1inch, Yearn, CowSwap) search across multiple DEXs and protocols to find you the best price or yield. They're the "meta-layer" of DeFi. Composability means protocols can build on top of each other like LEGO bricks.

**Analogy**: "A travel aggregator (Kayak) searches all airlines to find the cheapest flight. 1inch searches all DEXs to find the cheapest swap. Yearn automatically moves your money to the highest-yielding protocol."

**Key aggregators**:
- **1inch** — DEX aggregator. Splits your swap across multiple DEXs for best price.
- **Yearn Finance** — yield aggregator. Auto-compounds and moves funds between protocols.
- **CowSwap** — intent-based DEX. Solver competition for best execution, MEV-protected.

**Composability**: This is DeFi's superpower.
- Deposit ETH in Lido → get stETH
- Deposit stETH in Aave → borrow USDC
- Use USDC to provide liquidity on Uniswap → earn fees
- Stake LP tokens in Yearn → auto-compound

One ETH can generate 3-4 layers of yield simultaneously. But each layer adds risk — if any protocol in the chain fails, everything below it is affected.

**Check**: "What are the benefits and risks of 'money legos' where each protocol builds on another?"

**Task**: Visit 1inch.io. Compare the price for swapping 1 ETH to USDC with Uniswap's direct price. Is there a difference?
