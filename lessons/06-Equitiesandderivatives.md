# 6. Equities and Derivatives
 
[Back to contents](../README.md)
 
## Summary
 
*This week covers four concepts when talking about Equities and Derivatives*
 
**Forward contracts**
 
**The fair forward price**
 
**Options**
 
**Call-put parity and American calls**
 
____________________________________________________________________________________________________________________________________________________________________________________________________________________________
 
__*Section 1: Forward contracts*__
 
A forward is an agreement today to buy or sell $N$ shares at a fixed price $K$ at time $T$, and both sides have to go through with it. It's used to fix a price now, like an airline fixing next year's fuel cost. At expiry the buyer gets $N(S_T - K)$ and the seller gets $N(K - S_T)$.
 
__*Section 2: The fair forward price*__
 
The fair forward price comes from no-arbitrage, not from a model of the share. A bank selling forward can borrow $NS_0$, buy the shares now and hand them over at $T$, so charging $F_T = \frac{S_0}{D(T)}$ leaves it with no risk.
 
__*Section 3: Options*__
 
A call is the right but not the obligation to buy at the strike $K$ at time $T$, and a put is the right to sell. You only use it when it pays, so the payoffs are $(S_T - K)^+$ for a call and $(K - S_T)^+$ for a put, where $(x)^+ = \max(x, 0)$. Since an option can't lose money at expiry you pay a premium for it, but a forward costs nothing to enter.
 
__*Section 4: Call-put parity and American calls*__
 
A call minus a put has the same payoff as a forward at $K$, so $C(K,T) - P(K,T) = S_0 - D(T)K$. An American call can be exercised any time before $T$, but with no dividends and positive rates it's never worth it early, because parity gives $C \ge S - D(T)K$, which is more than the $S - K$ you'd get by exercising.
 
## My example
What the letters mean
- $S_0$: share price today, $S_T$: share price at expiry
- $K$: the agreed price (forward) or strike price (option)
- $T$: expiry time, in years
- $N$: number of shares
- $D(T)$: the discount factor to time $T$
- $F_T$: the fair forward price
- $C(K,T)$, $P(K,T)$: prices of a call and a put with strike $K$ and expiry $T$
- $(x)^+$: $\max(x, 0)$
 
A company has to buy 2,000 shares in a supplier in a year. The share price today is £50 and the one-year rate is 4%, so $D(1) = \frac{1}{1.04}$. **Should it fix the price with a forward, buy call options, or do nothing?**
 
__*Forward contracts*__
**Values:** $N = 2000$, $K = 52$, $T = 1$
 
Say the company agrees a forward to buy at £52. Its payoff at expiry is $2000(S_T - 52)$:
- $S_T = 58$: $2000(58 - 52)$ = £12,000
- $S_T = 44$: $2000(44 - 52)$ = −£16,000
 
Either way it ends up paying £52 a share. No uncertainty, but no benefit if the price falls either.
 
__*The fair forward price*__
**Values:** $S_0 = 50$, $D(1) = \frac{1}{1.04}$, $N = 2000$
 
$F_1 = \frac{S_0}{D(1)} = 50 \times 1.04 = 52$
 
So £52 is the fair price. The bank borrows $2000 \times 50$ = £100,000 and buys the shares, then at $T = 1$ it owes £104,000 and gets $2000 \times 52$ = £104,000, so no risk. If it charged £52.30 it would make $2000 \times 0.30$ = £600 for free.
 
__*Options*__
**Values:** $K = 52$, call premium $C = 4.20$ per share, $N = 2000$
 
Instead the company could buy 2,000 calls with strike £52. They cost $2000 \times 4.20$ = £8,400 today, which is $8400 \times 1.04$ = £8,736 at expiry.
- $S_T = 58$: payoff $2000(58 - 52)^+$ = £12,000, so a net gain of £3,264
- $S_T = 44$: payoff $2000(44 - 52)^+$ = £0, so a net loss of £8,736
 
__*Call-put parity and American calls*__
**Values:** $C = 4.20$, $S_0 = 50$, $K = 52$, $D(1) = \frac{1}{1.04}$
 
$P(52,1) = C(52,1) - S_0 + D(1)K = 4.20 - 50 + \frac{52}{1.04} = 4.20$
 
The put costs the same as the call because the strike is the forward price, so $S_0 - D(1)K = 0$.
 
If the calls were American and the share was £56 after six months, exercising would give $56 - 52$ = £4 a share. But by parity the call is worth at least $56 - \frac{52}{1.04^{0.5}} = 5.01$, so keeping it is better.
 
**Overall**, if the company wants certainty the forward fixes the cost at £52 with nothing to pay upfront. If it wants protection from a price rise but still wants to benefit from a fall, the calls do that for £8,400. Doing nothing leaves it fully exposed.
 
## Solved exercises
 
### Exercise 1.3 (from Exercise Sheet 6)
*Question: Write down call–put parity when interest is continuously compounded.*
 
**Values:** $D(T) = e^{-rT}$
 
Parity is $C - P = S_0 - D(T)K$, and with continuous compounding $D(T) = e^{-rT}$, so $C - P = S_0 - Ke^{-rT}$.
 
### Exercise 1.4 (from Exercise Sheet 6)
*Question: A stock trades at £12. European calls and puts with $K = 30$ and $T = 10$ cost £12.50 and £14.50. Assuming continuous compounding, use call–put parity to find the interest rate.*
 
**Values:** $S_0 = 12$, $K = 30$, $T = 10$, $C = 12.5$, $P = 14.5$, $D(10) = e^{-10r}$
 
Rearranging parity: $P + S_0 = C + Ke^{-10r}$
 
$14.5 + 12 = 12.5 + 30e^{-10r}$, so $e^{-10r} = \frac{14}{30}$
 
$-10r = \ln\left(\frac{14}{30}\right) = -0.7621$, so $r = 7.62\%$

## Spreadsheet


[06-EquitiesandDerivatives.xlsx](../spreadsheets/06-EquitiesandDerivatives.xlsx):
Uses Exercise 6 from Sheet 6, holding 5 puts and 10 calls with strike £50. Change the strike and the number of puts and calls in B6:B8. Rows 11–21 show the payoff of the puts, the calls and the total for share prices from £0 to £100. The total is zero at £50 and goes up on both sides, faster above the strike because there are more calls than puts. It's the payoff at expiry only, so the premiums aren't taken off.
