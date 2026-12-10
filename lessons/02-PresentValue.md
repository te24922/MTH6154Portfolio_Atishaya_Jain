# 2. Present Value

[Back to contents](../README.md)

## Summary

*This week covers four concepts when talking about present Value*

**Present Value and discount factors**

**NPV, perpetuities and geometric sums**

**Balancing assets and liabilities and market risk**

**IRR**

____________________________________________________________________________________________________________________________________________________________________________________________________________________________

__*Section 1: Present value and discount factors*__

£1 today is worth more than £1 later, so money from different dates can't just be added up. The discount factor $D(t)$ is what £1 paid at time $t$ is worth today, and it depends on how the rate is compounded: $D(t) = (1+r)^{-t}$ annually, $D(t) = e^{-rt}$ continuously, or $D(t) = \left(1 + \frac{r}{12}\right)^{-k}$ monthly over $k$ months.


__*Section 2: NPV, perpetuities and geometric sums*__

NPV is every cash flow discounted to today and added up, $\text{NPV} = \sum_i D(t_i)\,C_i$. Regular payments make a geometric series, so $x^a + \dots + x^b = \frac{x^a - x^{b+1}}{1-x}$ saves adding them one at a time. A perpetuity pays £C a year forever and is worth $\frac{C}{r}$.

__*Section 3: Balancing assets and liabilities, and market risk*__

Assets are money in and liabilities are money out, and they balance when the NPV is zero. That only holds at today's rate, so if rates move a balanced deal can start making or losing money. That's market risk.

__*Section 4: IRR*__

The IRR is the rate that makes the NPV zero, $C_0 + \frac{C_1}{(1+r)^{t_1}} + \dots + \frac{C_n}{(1+r)^{t_n}} = 0$. If you pay once at the start and only get paid after, there's exactly one IRR. If all cash flows are positive there's none, and if the signs keep switching there can be more than one.


## My example
 What the letters mean
- $C_i$: the cash flow at time $t_i$ (positive if I receive it, negative if I pay it)
- $t$: time, in years; $k$: time, in months
- $r$: the interest rate per year
- $D(t)$: the discount factor, i.e. the value today of £1 paid at time $t$
- $\beta$: the one-period discount factor, here $\beta = \frac{1}{1 + r/12}$ for one month
- $\text{NPV}_+$, $\text{NPV}_-$: the present values of the money coming in (assets) and going out (liabilities)
- IRR: the rate that makes the NPV equal to zero

A guy who flips old printing press machines is offered one for £5,000. It pays him £150 at the end of every month for 3 years, then he can sell it for £1,000. Interest is 5% a year.
 
**Should he buy it?**
 
__*Present value and discount factors*__
**Values:** $C = 1000$, $t = 3$ years, $r = 0.05$
 
What the £1,000 resale is worth today depends on how the 5% is compounded:
- Annual: $1000(1.05)^{-3}$ = £863.84
- Continuous: $1000e^{-0.15}$ = £860.71
- Monthly: $1000\left(1 + \frac{0.05}{12}\right)^{-36}$ = £860.98
 
So it's only worth about £860 today either way. I'll use monthly from here.
 
__*NPV, perpetuities and geometric sums*__
**Values:** $C = 150$ for months $1$ to $36$, $\beta = \frac{1}{1 + 0.05/12}$, resale = 1000 at month 36, price = 5000
 
The 36 payments are worth $150 \cdot \frac{\beta - \beta^{37}}{1 - \beta}$ = £5,004.86 today.
Add the resale: $\text{NPV}_+$ = £5,004.86 + £860.98 = £5,865.83
$\text{NPV} = 5865.83 - 5000$ = £865.83, which is positive so it's worth buying
 
If the seller offered £200 a year forever instead, that's $\frac{200}{0.05}$ = £4,000, less than the £5,000 price.
 
__*Balancing assets and liabilities and market risk*__
**Values:** $\text{NPV}_+$ = 5865.83, rates move to $r = 0.04$ or $r = 0.06$
 
Paying £5,865.83 would make it balanced, with $\text{NPV} = 0$. If he paid that and rates then moved:
- Rates go up to 6%: NPV = −£99.53, he loses
- Rates go down to 4%: NPV = +£101.88, he gains
 
The £150 a month is fixed, so it's worth less today when rates go up. Balanced doesn't mean no risk.
 
__*IRR*__
**Values:** $C_0 = -5000$, $C_1, \dots, C_{36} = 150$, plus 1000 at month 36
 
Solving $-5000 + \sum_{k=1}^{36} 150\beta^k + 1000\beta^{36} = 0$ gives a monthly IRR of 1.215%, which is $(1.01215)^{12} - 1 = 15.6\%$ a year.
 
He pays once at the start and only gets paid after, so this is the only IRR. If he had to pay to get rid of the machine at the end, the signs would switch twice and there could be two IRRs or none.
 
**Overall**, he should buy it. The NPV is positive and 15.6% is well above 5%. The main risk is rates going up, which makes the fixed £150 a month worth less.
 
## Solved exercises
 
### Exercise 1.4 (from Exercise Sheet 2)
*Question: A perpetuity pays £2,500 every year at an effective rate of 4%. Find its present value if the first payment is (a) in one year, (b) today, (c) in 10 years.*
 
**Values:** $C = 2500$, $r = 0.04$
 
(a) $\frac{2500}{0.04}$ = £62,500
 
(b) Same as (a) plus a payment today that doesn't need discounting: £62,500 + £2,500 = £65,000
 
(c) At year 9 this looks like part (a), so it's worth £62,500 then. Discounting back 9 years: $\frac{62500}{1.04^9}$ = £43,911.67
 
### Exercise 1.5 (from Exercise Sheet 2)
*Question: What is the present value of a perpetuity if interest rates are zero or negative?*
 
$\text{PV} = \sum_{i=1}^{\infty} C\beta^i$ with $\beta = \frac{1}{1+r}$. If $r \le 0$ then $\beta \ge 1$, so the payments don't shrink and the sum goes to infinity. There's no finite value. $\frac{C}{r}$ only works for $r > 0$, at $r = 0$ it divides by zero and for $r < 0$ it gives a negative answer, which can't be right for positive payments.

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx): 
Uses Exercise 3 from Sheet 2, a £12,000 loan at 6% compounded monthly over 36 months. Change the loan, rate and number of months in B6:B8. B12 gives the monthly instalment (£365.06) from the geometric sum, and the table from row 20 splits each payment into interest and capital and shows the balance going down to zero. The NPV for the bank (B16) is £0 and the IRR (B17) is 6%, so the loan is balanced at its own rate. The table only goes to 60 months.
 
