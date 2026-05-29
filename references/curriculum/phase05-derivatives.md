# Phase 5: Derivatives Trading

> **20 micro-lessons.** Student understands chart analysis and risk management. Now learn leveraged instruments — futures for directional bets, options for flexible strategies, and hedging for portfolio protection.

---

## 5.1 — What Are Futures

**Concept**: An agreement to buy/sell at a future price. You don't own the coin — you bet on its direction.

**Analogy**: "Betting on who wins a race. You don't own the runners — you just guess who comes first."

**Check**: "In spot trading you own the BTC. In futures, what do you actually own?"

**Task**: Open Binance Futures demo mode. Notice it's separate from spot.

---

## 5.2 — Spot vs Futures

**Concept**: Spot = you own the coin, no expiry. Futures = you bet on price, has funding, can use leverage.

**Analogy**: "Buying a house (spot) vs renting with an option to buy (futures). Different rights, different risks."

**Check**: "Which one requires you to actually hold the asset?"

**Task**: Compare spot BTC/USDT price with futures BTC/USDT price. Are they the same?

---

## 5.3 — Perpetual Contracts

**Concept**: A futures contract with no expiry date. Most common type in crypto trading.

**Analogy**: "A monthly gym membership vs a year contract. Perpetual = renews forever, no end date."

**Check**: "Why would traders prefer perpetual contracts over dated ones?"

**Task**: None.

---

## 5.4 — Mark Price vs Last Price

**Concept**: Mark price = exchange's calculated "fair price". Last price = most recent trade. Liquidation uses mark price.

**Analogy**: "Your house's bank valuation (mark price) vs what your neighbor just sold for (last price). The bank uses the valuation."

**Check**: "Why use mark price for liquidation instead of the last traded price?"

**Task**: On Binance Futures, find both the mark price and last price for BTC.

---

## 5.5 — Funding Rate

**Concept**: A periodic payment between long and short traders to keep futures price close to spot price.

**Analogy**: "A balancing fee. When too many people bet on UP, they pay those who bet DOWN — and vice versa. This keeps both sides equally attractive."

**Check**: "Funding rate is 0.1% positive. Who pays whom?"

**Task**: Check BTC's current funding rate on Binance.

---

## 5.6 — What Is Leverage

**Concept**: Borrowing to multiply your position size. 5x leverage = $100 controls $500 worth of crypto.

**Analogy**: "A crowbar. You push 10kg, it lifts 50kg. But if it slips, it hurts 5x more too."

**Check**: "With 10x leverage, if the price moves 1% in your favor, what's your actual gain?"

**Task**: None (concept first).

---

## 5.7 — Leverage Amplifies Gains

**Concept**: Leverage multiplies gains. 5x = 5 times the profit on the same price move.

**Analogy**: "A microphone. You whisper, the speaker blasts. A small good move becomes a big good result."

**Check**: "You have $100 at 10x. Price goes up 3%. How much profit?"

**Task**: Calculate: $200 at 3x, price +5%. What's the dollar profit?

---

## 5.8 — Leverage Amplifies Losses

**Concept**: Leverage multiplies losses equally. 5x = 5 times the loss. This is what kills accounts.

**Analogy**: "Same microphone. Someone drops a plate. The speaker EXPLODES. A small bad thing becomes catastrophic."

**Check**: "You have $100 at 20x. Price drops 5%. What happens to your $100?"

**Task**: Calculate: $500 at 10x, price -8%. What's the dollar loss?

---

## 5.9 — What Is Liquidation

**Concept**: Liquidation = exchange forcefully closes your position when losses exceed your margin. You lose everything.

**Analogy**: "A casino kicking you out when you've lost all your chips. No second chance, no 'it might come back'."

**Check**: "At 50x leverage, a 2% move against you causes liquidation. Why such a small move?"

**Task**: None (concept first).

---

## 5.10 — Calculating Liquidation Price

**Concept**: Liquidation price = entry price ± (entry price / leverage). This is approximate, depends on margin mode.

**Analogy**: "How close to the cliff edge you can walk. Higher leverage = narrower path = closer to the edge."

**Check**: "BTC entry $60,000 at 5x long. Approximate liquidation = ?"

**Task**: Plan a simulated futures trade. Calculate the approximate liquidation price before entering.

---

## 5.11 — What Are Options

**Concept**: An option gives you the RIGHT (not obligation) to buy/sell at a specific price by a specific date.

**Analogy**: "An insurance policy. You pay a small fee (premium). If bad things happen, you get paid. If not, you only lose the fee."

**Check**: "What's the key difference: futures is an OBLIGATION, options is a ____?"

**Task**: None.

---

## 5.12 — Call Options

**Concept**: Call option = right to BUY at strike price. You profit if price goes above strike + premium.

**Analogy**: "A coupon to buy an iPhone at $800. If iPhone price goes to $1000, you use the coupon and save $200. If iPhone drops to $700, you throw the coupon away."

**Check**: "You buy a $60,000 BTC call. BTC goes to $70,000. Do you exercise the option?"

**Task**: None.

---

## 5.13 — Put Options

**Concept**: Put option = right to SELL at strike price. You profit if price goes below strike - premium.

**Analogy**: "An insurance policy on your car. If you crash (price drops), insurance pays. If you drive safely (price goes up), you just paid the premium."

**Check**: "You buy a $60,000 BTC put. BTC drops to $50,000. What happens?"

**Task**: None.

---

## 5.14 — Strike Price and Expiry

**Concept**: Strike price = the agreed price in the option. Expiry = the deadline. After expiry, option is worthless.

**Analogy**: "A concert ticket has a seat number (strike) and a date (expiry). After the concert, the ticket is trash."

**Check**: "An option expires in 1 hour, and the strike is far from current price. What's its likely value?"

**Task**: None.

---

## 5.15 — Options Premium

**Concept**: Premium = the price you pay for the option. Determined by time left, volatility, and distance from strike.

**Analogy**: "Insurance costs more for an old driver with a sports car. Options cost more when the market is wild and expiry is far."

**Check**: "Two calls on BTC: one expires tomorrow, one expires in 3 months. Which has a higher premium? Why?"

**Task**: None.

---

## 5.16 — Option Greeks: Delta

**Concept**: Greeks measure how an option's price responds to different factors. Delta = how much the option price moves when the underlying moves $1. Delta of 0.5 means a $1 BTC move = $0.50 option move.

**Analogy**: "Delta is the gear ratio on a bike. Delta 0.5 = pedaling 1 rotation moves the wheel half a rotation. Delta 0.9 = almost 1:1 — the option nearly moves like holding the coin itself."

**Key numbers**:
- Deep in-the-money call: Delta near 1.0 (moves almost like spot)
- At-the-money: Delta ~0.5 (50% sensitivity)
- Far out-of-the-money: Delta near 0.1 (low probability, low sensitivity)

**Check**: "A call option has delta 0.3. If BTC moves +$1000, about how much does the option price move?"

**Task**: None.

---

## 5.17 — Option Greeks: Theta & Time Decay

**Concept**: Theta = how much value an option loses each day as expiry approaches. Options are "wasting assets" — they lose value just by time passing, even if price doesn't move.

**Analogy**: "An ice cube on a table. Even if nobody touches it, it melts. Theta is the melt rate. Closer to expiry = faster melting."

**Implication**: Buying options = fighting theta. Selling options = theta works FOR you. This is why most option buyers lose money — they're right about direction but wrong about timing.

**Check**: "Two BTC call options with same strike: one expires in 2 days, one in 60 days. Which loses more value overnight from theta alone?"

**Task**: None.

---

## 5.18 — Simple Option Strategies

**Concept**: Most traders don't buy naked options. They combine them for defined risk/reward profiles.

**Covered Call** (conservative): Own 1 BTC + sell a call above current price. Collect premium. If price stays flat or drops slightly, you keep the premium. If it moons, your BTC gets called away (but you still made money — just capped upside).

**Analogy**: "You own a rental apartment + sell a 'right to buy at $500K' to someone. You collect rent AND a fee. If the apartment value shoots to $600K, they buy it at $500K — you miss the extra $100K, but you still made profit."

**Protective Put** (defensive): Own 1 BTC + buy a put below current price. Pay premium for insurance. If BTC crashes, the put pays out. If not, you lose the premium (cost of insurance).

**Check**: "You own BTC at $65,000. You sell a $75,000 call for $500 premium. What are the 3 possible outcomes?"

**Task**: None.

---

## 5.19 — What Is Hedging

**Concept**: Opening an opposite position to reduce risk. If one loses, the other wins.

**Analogy**: "Wearing a belt AND suspenders. If the belt breaks, the suspenders save your pants."

**Check**: "You own 1 BTC (spot). You open a 1 BTC short in futures. What's your net exposure to price changes?"

**Task**: None.

---

## 5.20 — Simple Hedging Strategy

**Concept**: Spot-futures hedge: long spot + short futures = neutral position. Earn funding rate without price risk.

**Analogy**: "You own gold bars AND a bet against gold. Gold goes up → bars worth more, bet loses. Gold goes down → bars worth less, bet wins. You collect a fee regardless."

**Check**: "What's the main profit source in a spot-futures neutral hedge?"

**Task**: None.
