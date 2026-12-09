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

**Values:** $`s_1 = 0.04`$, $`s_2 = 0.045`$

$D(1) = \frac{1}{1.04} = 0.9615$ and $D(2) = \frac{1}{1.045^2} = 0.9157$

These are just the prices today of ZCBs paying £1 at years 1 and 2.


__* Forward rates and FRAs*__
**Values:** $`s_1 = 0.04`$, $`s_2 = 0.045`$, $`t_1 = 1`$, $`t_2 = 2`$, deposit = 1000000

$$1 + f_{1,2} = \frac{1.045^2}{1.04} \quad\Rightarrow\quad f_{1,2} = 5.00\%$$

With the FRA, the company pays in £1m at $t = 1$ and gets back $1000000 \times 1.05$ = **£1,050,024.04** at $t = 2$. Guaranteed, whatever rates do.

The forward rate is higher than both spot rates. That's because the curve slopes upwards.

**What if a bank offered 5.5% instead?** That's too generous, so the company would:
1. Today, borrow £961,538.46 (£1m × $D(1)$) for 2 years at 4.5%, and deposit it for 1 year at 4%.
2. At $t = 1$, the deposit pays £1m. Put it into the FRA.
3. At $t = 2$, the FRA pays £1,055,000 and you repay £1,050,024.04.

That leaves **£4,975.96 for free**, which is an arbitrage. So the fair rate **must** be 5.00%.


__*Random interest rates*__

**Values:** $P = 1000000$, $\Delta T = 1$, target $K = 1050024.04$ (the FRA amount)

If the company does not hedge, the rate it receives in year 2 is unknown today and is modelled as a random variable.

**Discrete case:** $R$ takes the value 4% or 6%, each with probability ½.
- Outcomes: $1000000e^{0.04}$ = £1,040,810.77 or $1000000e^{0.06}$ = £1,061,836.55
- Expected value: £1,051,323.66

**Normal case:** $R \sim N(0.048, 0.01^2)$, so the cash at maturity is $1000000e^{0.048 + 0.01Z}$.
- Expected value: $1000000e^{0.048 + 0.01^2/2}$ = £1,049,223.12, which is slightly below the FRA amount
- Probability of exceeding the FRA amount: $\mathbb P\left(Z > \frac{\ln(1.050024) - 0.048}{0.01}\right) = \mathbb P(Z > 0.081) = 46.8\%$

Under the normal model, leaving the deposit unhedged gives a lower expected value than the FRA and exceeds the FRA amount in fewer than half of outcomes.

__*Lognormal and the convexity adjustment*__

**Values:** $P = 1000000$, $n = 4$, $`R_1 = 0.04`$ (known), $`R_2, R_3, R_4`$ i.i.d. $N(0.048, 0.01^2)$

Suppose instead that the company rolls the £1m over for 4 years. Since the rates are independent and normal, their sum is also normal, $`R_2 + R_3 + R_4 \sim N(3 \times 0.048,\ 3 \times 0.01^2)`$, and so the growth factor is lognormal.

$$\mathbb E(P_4) = 1000000\,e^{0.04}\,e^{3(0.048) + 3(0.01)^2/2}$$

This gives £1,202,196.14. Without the $\sigma^2/2$ terms, the result would be $1000000e^{0.04 + 3(0.048)}$ = £1,202,015.82.

The convexity adjustment therefore adds £180.32 to the expected value. It is small here because $\sigma$ is small, but it is always positive: since $e^x$ is convex, uncertainty in the rate raises the expected value of the deposit.

**Conclusion:** the company should take the FRA. It guarantees £1,050,024.04 with no rate risk, whereas the unhedged deposit has a lower expected value under the normal model and less than a 50% chance of doing better. The FRA transfers the rate risk to the bank.


### Exercise 1.1 (Sheet 5)
*Question: The rate for a one-year deposit made in a year's time is $R = 3\%$ with probability 0.3, or $R = 3.5\%$ with probability 0.7. A deposit of £P is made. Find the amount at the end of the deposit and its expected value if 
(a) $R$ is continuously compounded
(b) $R$ is the effective rate.**

**Values:** $R = 0.03$ (probability 0.3) or $R = 0.035$ (probability 0.7)

(a) The growth factor is $e^R$, so the amount at the end is a random variable:
- $Pe^{0.03} = 1.030455P$ with probability 0.3
- $Pe^{0.035} = 1.035620P$ with probability 0.7

$$\mathbb E(Pe^R) = P\left(0.3e^{0.03} + 0.7e^{0.035}\right) = 1.034070P$$

(b) The growth factor is $1 + R$:
- $1.03P$ with probability 0.3
- $1.035P$ with probability 0.7

$$\mathbb E(P(1+R)) = P(0.3 \times 1.03 + 0.7 \times 1.035) = 1.0335P$$

The two conventions give similar but not identical answers, since they differ only in how the rate is compounded over the year.

### Exercise 1.2 (Sheet 5)
*Question:Treating the same $R$ as a continuously compounded rate, find (a) $\mathbb E(R)$, 
(b) $e^{\mathbb E(R)}$
(c) $\mathbb E(e^R)$
(d) state whether $\mathbb E(e^R)$ should equal $e^{\mathbb E(R)}$.* 

**Values:** $R = 0.03$ (probability 0.3) or $R = 0.035$ (probability 0.7)

(a) $\mathbb E(R) = 0.3 \times 0.03 + 0.7 \times 0.035 = 0.0335 = 3.35\%$

(b) $e^{\mathbb E(R)} = e^{0.0335} = 1.034067$

(c) $\mathbb E(e^R) = 0.3e^{0.03} + 0.7e^{0.035} = 1.034070$

(d) No. Since $e^x$ is convex, Jensen's inequality gives $\mathbb E(e^R) > e^{\mathbb E(R)}$. The expected growth factor (1.034070) is slightly larger than the growth factor at the expected rate (1.034067). This difference is the convexity adjustment from the summary.


## Spreadsheet

[05-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx): what it
does, which cells to change and what to look at.
