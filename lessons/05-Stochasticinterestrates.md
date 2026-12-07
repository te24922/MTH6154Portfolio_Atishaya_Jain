# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary

*This week covers four concepts when talking about stochastic interest rates. It's interesting because you can split it into two halves: rates you can lock in today (**spot rates, and forward rates through FRAs**) and rates that are **random (surprise surprise)**, which lead on to the **lognormal distribution and the convexity adjustment**.*

**Spot rates**

**Forward rates and FRAs**

**Random interest rates**

**Lognormal and the convexity adjustment**

____________________________________________________________________________________________________________________________________________________________________________________________________________________________

__*Section 1: Spot rates*__

A **spot rate** is the yearly rate you can lock in **today** for money up to time $T$. That's all it is.

You can get it straight from a discount factor (or a ZCB price, which is the same thing). Just rearrange the formula below for $s_T$. If you're given a continuous rate $r$, the spot rate is $s_T = e^r - 1$.

$$D(T) = \frac{1}{(1+s_T)^T}$$


__*Section 2: Forward rates and FRAs*__

An **FRA** (forward rate agreement) lets you fix a rate **today** for a deposit or loan that **starts later**. Companies like them because they get rid of the worry about rates moving in the meantime.

The fair forward rate isn't plucked out of thin air. It's set by the spot rates. Depositing straight to $t_2$ has to give you the same as depositing to $t_1$ and then rolling over at the forward rate. If it didn't, someone could make free money.

And that's the arbitrage. If a bank quotes a different rate, you borrow to one date, lend to the other, and use the FRA to pocket a **risk-free profit**.

$$(1+f_{t_1,t_2})^{t_2-t_1} = \frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}}$$

__*Section 3: Random interest rates*__

Some future rates **can't** be locked in, so you treat them as **random**. If the continuously compounded rate is $R$, your deposit grows to $Pe^{R\Delta T}$.

- If $R$ only takes a few values, the expected amount is just a **probability-weighted average**. Easy.
- If $R$ is normal, write it as $R = \mu + \sigma Z$.

For "what's the chance I end up with more than $K$?", don't panic. **Take logs, standardise to $Z$, then use the normal table.**

$$P\,e^{R\Delta T}, \quad R = \mu + \sigma Z, \qquad \mathbb P(\text{cash} > K) = \mathbb P\left(Z > \frac{\ln(K/P)/\Delta T - \mu}{\sigma}\right)$$


__*Section 4: Lognormal and the convexity adjustment*__

$X$ is **lognormal** if $\ln X$ is normal, i.e. $X = e^Y$. It can never be negative, which is exactly what you want for a growth factor like $e^R$.

Roll a deposit over several years with i.i.d. normal rates and the rates simply **add up in the exponent**, so the total is still lognormal. (Independence is what lets you add the variances. It's not very realistic, but it makes the maths much nicer.)

The expected value gets an extra $\sigma^2/2$ each year. This is the **convexity adjustment**. It happens because $e^x$ is convex, so by Jensen's inequality $\mathbb E(e^R) > e^{\mathbb E(R)}$. **Randomness pushes the average up.**

$$\mathbb E(X) = e^{\mu+\sigma^2/2}, \qquad \text{Var}(X) = e^{2\mu+\sigma^2}\left(e^{\sigma^2}-1\right), \qquad \mathbb E(P_n) = Pe^{R_1}e^{(n-1)\mu+(n-1)\sigma^2/2}$$

## My example
 What the letters mean
- $s_T$: the spot rate to time $T$ (annual)
- $D(T)$: the discount factor to time $T$
- $`f_{t_1,t_2}`$: the forward rate from $`t_1`$ to $`t_2`$, fixed today
- $R$: the continuously compounded rate over a future period (random)
- $\mu$, $\sigma$: the mean and standard deviation of $R$
- $Z$: a standard normal variable, $Z \sim N(0,1)$
- $\Delta T$: the length of the deposit, in years
- $K$: the target amount you want to beat
- $P_n$: the amount after rolling the deposit for $n$ years

"Attempted" real world Scenario: 

I'm offered a vending machine for £5,000. It pays me £150 at the end of every month for 3 years, and then I can sell it for £1,000. Interest is 5% a year.

A company knows it'll have **£1m** of spare cash in a year and wants to deposit it from $t = 1$ to $t = 2$. The 1-year spot rate is 4% and the 2-year spot rate is 4.5%.

**The question: lock in a rate now with an FRA, or wait and take whatever rate is going?**

__*Spot ratess*__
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
