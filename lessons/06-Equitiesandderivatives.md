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

A company must buy 2,000 shares of a supplier in one year's time. The share price today is £50 and the one-year interest rate is 4%, so $D(1) = \frac{1}{1.04}$. **Should the company fix the price with a forward, protect itself with call options, or do nothing?**



__*Present value and discount factors*__
**Values:** $C = 1000$, $t = 3$ years, $r = 0.05$

The present value of the £1,000 resale depends on how the 5% is quoted:
- Annual: $1000(1.05)^{-3}$ = £863.84
- Continuous: $1000e^{-0.15}$ = £860.71
- Monthly: $1000\left(1 + \frac{0.05}{12}\right)^{-36}$ = £860.98

Each way, £1,000 in 3 years is only worth about £860 today. From here on I use monthly compounding.

__*NPV, perpetuities and geometric sums*__
**Values:** $C = 150$ for months $1$ to $36$, $\beta = \frac{1}{1 + 0.05/12}$, resale = 1000 at month 36, price = 5000

Using the geometric sum, the 36 payments are worth $150 \cdot \frac{\beta - \beta^{37}}{1 - \beta}$ = £5,004.86 today.
Adding the resale gives $\text{NPV}_+$ = £5,004.86 + £860.98 = £5,865.83.
So $\text{NPV} = 5865.83 - 5000$ = £865.83, which is positive, so the machine is worth buying.

Say the seller instead offered £200 a year forever. At 5%, that's worth $\frac{200}{0.05}$ = £4,000, which is less than the £5,000 asking price.

__*Balancing assets and liabilities and market risk*__
**Values:** $\text{NPV}_+$ = 5865.83, rates move to $r = 0.04$ or $r = 0.06$

A balanced price would be £5,865.83, because then $\text{NPV}_+ = \text{NPV}_-$ and $\text{NPV} = 0$.
Say I paid exactly that, and then rates moved:
- Rates rise to 6%: NPV = −£99.53, so I lose
- Rates fall to 4%: NPV = +£101.88, so I gain

My income is fixed, so when rates rise it's worth less in today's money. The deal was balanced, but it still carries market risk.

__*IRR*__

**Values:** $C_0 = -5000$, $C_1, \dots, C_{36} = 150$, plus 1000 at month 36

Solve $-5000 + \sum_{k=1}^{36} 150\beta^k + 1000\beta^{36} = 0$ for the monthly rate.
This gives a monthly IRR of 1.215%, which is $(1.01215)^{12} - 1 = 15.6\%$ a year as an effective rate.

There's one negative cash flow at the start and only positive ones after it, so this IRR is guaranteed to be the only one. If I had to pay to get the machine taken away at the end, the signs would switch twice, and there could be two IRRs or none.

**Overall**, I'd buy it. The NPV is positive and the IRR of 15.6% is well above the 5% rate. The main risk is rates rising, which would make my fixed £150 a month worth less.

### Exercise 1.4 (from Exercise Sheet 2)
*Question: A perpetuity pays £2,500 every year at an effective rate of 4%. Find its present value if the first payment is  (a) in one year, 
    (b) today, 
    (c) in 10 years.
*
**Values:** $C = 2500$, $r = 0.04$

(a) $\frac{C}{r} = \frac{2500}{0.04}$ = £62,500

(b) This is the same as (a) plus one extra payment today, which doesn't need discounting: £62,500 + £2,500 = £65,000

(c) From year 9, this looks just like part (a), so it's worth £62,500 at year 9. Discounting that back 9 years: $\frac{62500}{1.04^9}$ = £43,911.67

The later the payments start, the less the perpetuity is worth today.

### Exercise 1.5 (from Exercise Sheet 2)
*Question:* What is the present value of a perpetuity if interest rates are zero or negative?

$\text{PV} = \sum_{i=1}^{\infty} C\beta^i$ with $\beta = \frac{1}{1+r}$. If $r \le 0$ then $\beta \ge 1$, so the payments never shrink when I discount them, and the sum goes to infinity. That means the perpetuity has no finite value. The $\frac{C}{r}$ formula only works when $r > 0$: at $r = 0$ it divides by zero, and at $r < 0$ it gives a negative value, which makes no sense for a stream of positive payments..

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

