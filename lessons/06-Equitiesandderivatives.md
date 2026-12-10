# 6. Equities and Derivatives

[Back to contents](../README.md)

## Summary

*This week covers four concepts when talking about Equities and derivatives*

**Forward Contracts**

**The fair forward price**

**Options**

**Call-put parity and American Calls**

____________________________________________________________________________________________________________________________________________________________________________________________________________________________

__*Section 1: Forward Contracts*__

A **forward** is an agreement made today to buy or sell $N$ shares (or anything else) at a fixed price $K$ at a future time $T$. Both sides **must** go through with it. People use forwards to fix a price now and remove the risk of it moving. An airline, for example, can fix what it will pay for fuel next year. Forwards are agreed privately (over the counter), so they can be tailored. Futures are the standardised, exchange-traded version.

At expiry, the buyer gains if the share price ends up above $K$ and loses if it ends up below. The seller's payoff is the exact opposite.

$$\text{buyer: } N(S_T - K), \qquad \text{seller: } N(K - S_T)$$


__*Section 2: The fair forward price*__

The fair forward price is set by no-arbitrage, and you don't need any model of how the share moves. A bank that agrees to sell $N$ shares at time $T$ can **borrow** $NS_0$ today, **buy** the shares straight away, and **deliver** them at $T$. At that point it owes $NS_0/D(T)$. So if it charges exactly that, it carries no risk at all. Any other price would give someone a risk-free profit.

$$F_T = \frac{S_0}{D(T)}$$

__*Section 3: Options*__

A **call** is the right, but not the obligation, to **buy** at the strike $K$ at time $T$. A **put** is the right to **sell** at $K$. You only exercise when it pays: a call when $S_T > K$ and a put when $S_T < K$. Because an option can never lose you money at expiry, it costs a **premium** upfront, a bit like insurance. A forward can go either way, so it costs nothing to enter. Payoffs are written with the hockey-stick function $(x)^+ = \max(x, 0)$.

$$\text{call: } (S_T - K)^+, \qquad \text{put: } (K - S_T)^+$$
__*Section 4: Call-put parity and American Calls*__

Since $(S - K)^+ - (K - S)^+ = S - K$, holding a call and selling a put gives exactly the same payoff as a forward at price $K$. That's a fair forward (worth 0) plus $F_T - K$ in cash at $T$. Same payoff means same price today, so call–put parity must hold. It doesn't depend on any model.

An **American** call can be exercised at any time up to $T$, but with no dividends and positive rates it's **never worth exercising early**. Parity gives $C \ge S - D(T)K$, which is more than the $S - K$ you'd get by exercising now. So you're always better off keeping the call (or selling it).

$$C(K,T) - P(K,T) = S_0 - D(T)K$$

Differentiating parity with respect to $S$ also shows that $\Delta_C - \Delta_P = 1$: calls gain value when the share price rises ($\Delta_C > 0$) and puts lose value ($\Delta_P < 0$).



## My example
 What the letters mean
- $S_0$: the share price today; $S_T$: the share price at expiry
- $K$: the agreed price (forward) or strike price (option)
- $T$: the expiry time, in years
- $N$: the number of shares
- $D(T)$: the discount factor to time $T$
- $F_T$: the fair forward price
- $C(K,T)$, $P(K,T)$: the prices of a call and a put with strike $K$ and expiry $T$
- $(x)^+$: $\max(x, 0)$

The last pseudo-industrial real world example in this guide: 

A company must buy 2,000 shares of a supplier in one year's time. The share price today is £50 and the one-year interest rate is 4%, so $D(1) = \frac{1}{1.04}$.

**Should the company fix the price with a forward, protect itself with call options, or do nothing?**



__*Forward contracts*__

**Values:** $N = 2000$, $K = 52$, $T = 1$

Suppose the company agrees a forward to buy at £52 per share. Its payoff at expiry is $2000(S_T - 52)$:
- If $S_T = 58$: $2000(58 - 52)$ = £12,000
- If $S_T = 44$: $2000(44 - 52)$ = −£16,000

In both cases the company ends up paying exactly £52 per share overall. The forward removes the uncertainty, but it also removes any benefit if the price falls.

__*The fair forward price*__
**Values:** $S_0 = 50$, $D(1) = \frac{1}{1.04}$, $N = 2000$

$$F_1 = \frac{S_0}{D(1)} = 50 \times 1.04 = 52$$

The fair forward price is £52, which is why it was used above. The bank hedges by borrowing $2000 \times 50$ = £100,000 today and buying the shares. At $T = 1$ it owes £104,000 and receives $2000 \times 52$ = £104,000 from the company, so it carries no risk. If the bank charged £52.30 instead, it would lock in a profit of $2000 \times 0.30$ = £600.

__*Options*__
**Values:** $K = 52$, call premium $C = 4.20$ per share, $N = 2000$

Instead, the company could buy 2,000 calls with strike £52. They cost $2000 \times 4.20$ = £8,400 today, which is worth $8400 \times 1.04$ = £8,736 at expiry.
- If $S_T = 58$: payoff $2000(58 - 52)^+$ = £12,000, so the net gain is £3,264
- If $S_T = 44$: payoff $2000(44 - 52)^+$ = £0, so the net loss is £8,736

__*Call-put parity and American Calls*__
**Values:** $\text{NPV}_+$ = 5865.83, rates move to $r = 0.04$ or $r = 0.06$

**Values:** $C = 4.20$, $S_0 = 50$, $K = 52$, $D(1) = \frac{1}{1.04}$

$$P(52,1) = C(52,1) - S_0 + D(1)K = 4.20 - 50 + \frac{52}{1.04} = 4.20$$

The put costs £4.20, the same as the call. This is because the strike equals the forward price, so $S_0 - D(1)K = 0$. Call minus put is then a fair forward, which is worth nothing.

Now suppose the calls were American, and after six months the share price is £56. Exercising early would give $56 - 52$ = £4 per share. However, by parity each call is worth at least

$$S_t - D(0.5)K = 56 - \frac{52}{1.04^{0.5}} = 5.01$$

so the call is worth at least £5.01 if kept, which is more than the £4 from exercising. Early exercise is therefore not optimal.

**Conclusion:** if the company wants certainty, the forward at £52 fixes its cost completely at no upfront charge. If it wants protection against a price rise while keeping the benefit of a fall, the calls do this for a premium of £8,400. Doing nothing leaves it fully exposed to the share price.

### Exercise 1.4 (from Exercise Sheet 2)
**Question:Write down call–put parity when interest is continuously compounded.* 

**Values:** $D(T) = e^{-rT}$

Call–put parity says $C - P = S_0 - D(T)K$, where $C$ and $P$ are the prices of a European call and put with strike $K$ and maturity $T$. With continuous compounding, $D(T) = e^{-rT}$, so

$$C - P = S_0 - Ke^{-rT}$$

### Exercise 1.5 (from Exercise Sheet 2)
*Question: A stock trades at £12. European calls and puts with $K = 30$ and $T = 10$ cost £12.50 and £14.50. Assuming continuous compounding, use call–put parity to find the interest rate.*

**Values:** $S_0 = 12$, $K = 30$, $T = 10$, $C = 12.5$, $P = 14.5$, $D(10) = e^{-10r}$

Rearranging parity as $P + S_0 = C + Ke^{-10r}$:

$$14.5 + 12 = 12.5 + 30e^{-10r} \quad\Rightarrow\quad 30e^{-10r} = 14 \quad\Rightarrow\quad e^{-10r} = 0.467$$

Taking logs:

$$-10r = \ln(0.467) = -0.7614 \quad\Rightarrow\quad r = 7.62\%$$


## Spreadsheet


[06-EquitiesandDerivatives.xlsx](../spreadsheets/06-EquitiesandDerivatives.xlsx): what it
does, which cells to change and what to look at. 
