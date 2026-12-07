# 2. Present Value

[Back to contents](../README.md)

## Summary

*This week covers four concepts when talking about stochastic interest rates. It's interesting because you can split it into two halves: rates you can lock in today (**spot rates, and forward rates through FRAs**) and rates that are **random (surprise surprise)**, which lead on to the **lognormal distribution and the convexity adjustment**.*

**Spot rates**

**Forward rates and FRAs**

**Random interest rates**

**Lognormal and the convexity adjustment**

____________________________________________________________________________________________________________________________________________________________________________________________________________________________

__*Section 1: Present value and discount factors*__

The present value of £C paid at time $t$ is how much I'd need to put in the bank today to have £C at time $t$. The discount factor $D(t)$ is the present value of £1 paid at time $t$, so it works like an exchange rate between "pounds at time $t$" and "pounds today". I can't just add up money from different dates, because £1 today is worth more than £1 in the future. I have to turn everything into today's pounds first.

$$D(t) = (1+r)^{-t} \text{ (annual)} \qquad D(t) = e^{-rt} \text{ (continuous)} \qquad D(t) = \left(1 + \tfrac{r}{12}\right)^{-k} \text{ (monthly, } k \text{ months)}$$

__*Section 2: NPV, perpetuities and geometric sums*__

NPV (net present value) is what you get when you discount every cash flow back to today and add them up. Regular payments form a geometric series, so instead of adding them one by one I can use "first minus the one after the last, over one minus the ratio". A perpetuity pays £C every year forever, and summing that infinite series gives just $C/r$.

$$\{NPV} = \sum_i D(t_i)\,C_i \qquad x^a + \dots + x^b = \frac{x^a - x^{b+1}}{1-x} \qquad \text{Perpetuity} = \frac{C}{r}$$

__*Section 3: Balancing assets and liabilities, and market risk*__

Assets are money coming in and liabilities are money going out. They're balanced when the NPV is zero, which means what comes in exactly pays for what goes out. That only holds at today's rate, though. If rates move, the present values change, and a deal that was balanced can start making or losing money. That's market risk. The gap-year idea is to save a fixed amount each month and then work out the most you can spend each month later, so that the savings exactly cover the spending.

__*Section 4: IRR*__

The IRR (internal rate of return) is the interest rate that makes the NPV zero. If the first cash flow is negative and all the later ones are positive (pay now, get paid later), there is always exactly one IRR. With other sign patterns it can go wrong. If every cash flow is positive the NPV is never zero, so there's no IRR, and if the signs switch back and forth there can be more than one.

$$C_0 + \frac{C_1}{(1+r)^{t_1}} + \dots + \frac{C_n}{(1+r)^{t_n}} = 0$$



## My example
 What the letters mean
- $C_i$: the cash flow at time $t_i$ (positive if I receive it, negative if I pay it)
- $t$: time, in years; $k$: time, in months
- $r$: the interest rate per year
- $D(t)$: the discount factor, i.e. the value today of £1 paid at time $t$
- $\beta$: the one-period discount factor, here $\beta = \frac{1}{1 + r/12}$ for one month
- $\text{NPV}_+$, $\text{NPV}_-$: the present values of the money coming in (assets) and going out (liabilities)
- IRR: the rate that makes the NPV equal to zero

Fake scenario 1: 

I'm offered a vending machine for £5,000. It pays me £150 at the end of every month for 3 years, and then I can sell it for £1,000. Interest is 5% a year.

**Should I buy it?** To decide, I'll find what each payment is worth today, add them up, check what happens if rates move, and work out the return I'd actually be getting.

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
