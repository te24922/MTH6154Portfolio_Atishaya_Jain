# 5. Stochastic Interest Rates
 
[Back to contents](../README.md)
 
## Summary
 
*This week covers four concepts when talking about Stochastic Interest Rates*
 
**Spot rates**
 
**Forward rates and FRAs**
 
**Random interest rates**
 
**Lognormal and the convexity adjustment**
 
____________________________________________________________________________________________________________________________________________________________________________________________________________________________
 
__*Section 1: Spot rates*__
 
The spot rate $s_T$ is the yearly rate you can lock in today for money up to time $T$. You get it from the discount factor (or ZCB price) by rearranging $D(T) = \frac{1}{(1+s_T)^T}$.
 
__*Section 2: Forward rates and FRAs*__
 
An FRA lets you fix a rate today for a deposit or loan that starts later. The fair forward rate comes from the spot rates, $(1+f_{t_1,t_2})^{t_2-t_1} = \frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}}$, because depositing straight to $t_2$ has to give the same as going to $t_1$ and rolling over. If a bank quotes anything else there's an arbitrage.
 
__*Section 3: Random interest rates*__
 
Some future rates can't be locked in, so they're treated as random, and a deposit grows to $Pe^{R\Delta T}$. If $R$ only takes a few values the expected amount is a probability weighted average. If $R = \mu + \sigma Z$ is normal, take logs and standardise: $\mathbb P(\text{cash} > K) = \mathbb P\left(Z > \frac{\ln(K/P)/\Delta T - \mu}{\sigma}\right)$.
 
__*Section 4: Lognormal and the convexity adjustment*__
 
$X$ is lognormal if $\ln X$ is normal, so it's never negative, and $\mathbb E(X) = e^{\mu+\sigma^2/2}$. With i.i.d. normal rates over several years the rates add up in the exponent, so the total is still lognormal. The extra $\sigma^2/2$ is the convexity adjustment, and it's there because $\mathbb E(e^R) > e^{\mathbb E(R)}$ since $e^x$ is convex.
 
## My example
What the letters mean
- $s_T$: the spot rate to time $T$ (annual)
- $D(T)$: the discount factor to time $T$
- $f_{t_1,t_2}$: the forward rate from $t_1$ to $t_2$, fixed today
- $R$: the continuously compounded rate over a future period (random)
- $\mu$, $\sigma$: mean and standard deviation of $R$
- $Z$: a standard normal, $Z \sim N(0,1)$
- $\Delta T$: length of the deposit, in years
- $K$: the target amount to beat
- $P_n$: the amount after rolling the deposit for $n$ years
 
A company knows it'll have £1m spare in a year and wants to deposit it from $t = 1$ to $t = 2$. The 1-year spot rate is 4% and the 2-year spot rate is 4.5%. **Should it lock in a rate now with an FRA, or wait and take whatever rate there is?**
 
__*Spot rates*__
**Values:** $s_1 = 0.04$, $s_2 = 0.045$
 
$D(1) = \frac{1}{1.04} = 0.9615$ and $D(2) = \frac{1}{1.045^2} = 0.9157$
 
These are the prices today of ZCBs paying £1 at years 1 and 2.
 
__*Forward rates and FRAs*__
**Values:** $s_1 = 0.04$, $s_2 = 0.045$, $t_1 = 1$, $t_2 = 2$, deposit = 1000000
 
$1 + f_{1,2} = \frac{1.045^2}{1.04}$, so $f_{1,2} = 5.00\%$
 
With the FRA the company puts in £1m at $t = 1$ and gets back £1,050,024.04 at $t = 2$ no matter what rates do. The forward rate is above both spot rates because the curve slopes up.
 
If a bank offered 5.5% instead, the company could:
1. Today, borrow £961,538.46 (£1m × $D(1)$) for 2 years at 4.5% and deposit it for 1 year at 4%
2. At $t = 1$ the deposit pays £1m, which goes into the FRA
3. At $t = 2$ the FRA pays £1,055,000 and the loan costs £1,050,024.04
 
That's £4,975.96 for nothing, so the fair rate has to be 5.00%.
 
__*Random interest rates*__
**Values:** $P = 1000000$, $\Delta T = 1$, $K = 1050024.04$ (the FRA amount)
 
Without the FRA, the year 2 rate is unknown today.
 
If $R$ is 4% or 6% with probability ½ each:
- $1000000e^{0.04}$ = £1,040,810.77 or $1000000e^{0.06}$ = £1,061,836.55
- Expected value: £1,051,323.66
 
If $R \sim N(0.048, 0.01^2)$:
- Expected value: $1000000e^{0.048 + 0.01^2/2}$ = £1,049,223.12, a bit below the FRA
- Chance of beating the FRA: $\mathbb P\left(Z > \frac{\ln(1.050024) - 0.048}{0.01}\right) = \mathbb P(Z > 0.081) = 46.8\%$
 
So under the normal model waiting is worse on average and beats the FRA less than half the time.
 
__*Lognormal and the convexity adjustment*__
**Values:** $P = 1000000$, $n = 4$, $R_1 = 0.04$ (known), $R_2, R_3, R_4$ i.i.d. $N(0.048, 0.01^2)$
 
If the company rolled the £1m over for 4 years instead, $R_2 + R_3 + R_4 \sim N(3 \times 0.048,\ 3 \times 0.01^2)$, so the growth is lognormal.
 
$\mathbb E(P_4) = 1000000\,e^{0.04}\,e^{3(0.048) + 3(0.01)^2/2}$ = £1,202,196.14
 
Without the $\sigma^2/2$ terms it would be $1000000e^{0.04 + 3(0.048)}$ = £1,202,015.82, so the convexity adjustment adds £180.32. It's small because $\sigma$ is small, but it's always positive.
 
**Overall**, the company should take the FRA. It gets £1,050,024.04 guaranteed, while waiting has a lower expected value and less than a 50% chance of doing better.
 
## Solved exercises
 
### Exercise 1.1 (from Exercise Sheet 5)
*Question: The rate for a one-year deposit made in a year's time is $R = 3\%$ with probability 0.3, or $R = 3.5\%$ with probability 0.7. A deposit of £P is made. Find the amount at the end of the deposit and its expected value if (a) $R$ is continuously compounded, (b) $R$ is the effective rate.*
 
**Values:** $R = 0.03$ (probability 0.3) or $R = 0.035$ (probability 0.7)
 
(a) The growth factor is $e^R$, so the amount is $Pe^{0.03} = 1.030455P$ with probability 0.3 or $Pe^{0.035} = 1.035620P$ with probability 0.7.
 
$\mathbb E(Pe^R) = P\left(0.3e^{0.03} + 0.7e^{0.035}\right) = 1.034070P$
 
(b) The growth factor is $1 + R$, so the amount is $1.03P$ with probability 0.3 or $1.035P$ with probability 0.7.
 
$\mathbb E(P(1+R)) = P(0.3 \times 1.03 + 0.7 \times 1.035) = 1.0335P$
 
### Exercise 1.2 (from Exercise Sheet 5)
*Question: Treating the same $R$ as a continuously compounded rate, find (a) $\mathbb E(R)$, (b) $e^{\mathbb E(R)}$, (c) $\mathbb E(e^R)$, (d) should $\mathbb E(e^R)$ equal $e^{\mathbb E(R)}$?*
 
**Values:** $R = 0.03$ (probability 0.3) or $R = 0.035$ (probability 0.7)
 
(a) $\mathbb E(R) = 0.3 \times 0.03 + 0.7 \times 0.035 = 3.35\%$
 
(b) $e^{\mathbb E(R)} = e^{0.0335} = 1.034067$
 
(c) $\mathbb E(e^R) = 0.3e^{0.03} + 0.7e^{0.035} = 1.034070$
 
(d) No. $e^x$ is convex so $\mathbb E(e^R) > e^{\mathbb E(R)}$, and 1.034070 is just above 1.034067. That gap is the convexity adjustment.

## Spreadsheet

[05-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx):
Uses Exercise 6 from Sheet 5, £100 deposited for 10 years with i.i.d. normal rates of mean 5.7% and variance 0.0008. Change the deposit, years, mean, variance and threshold in B6:B10. B15:B17 give the expected value (£177.54), the value without the convexity adjustment (£176.83) and the difference (£0.71). B18:B20 work out the chance of ending above 1.1 times the expected value, which is 13.3%. Rows 23–33 show both expected values year by year, and the gap gets bigger the longer the money is left.
