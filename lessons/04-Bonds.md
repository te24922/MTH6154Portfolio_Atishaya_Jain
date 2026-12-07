# 3. Bonds

[Back to contents](../README.md)

## Summary

*This week covers four concepts when talking about Bonds*

**What is a bond**

**Zero-Coupon Bonds and their yield**

**Fair price and no-arbitrage**

**Bond yield**

____________________________________________________________________________________________________________________________________________________________________________________________________________________________

__*Section 1: What is a bond?*__

A bond is a loan to a company or a government. I pay a price now, and they pay me fixed amounts back later. A share makes me a part-owner instead. If the company defaults, bondholders get paid before shareholders, which makes bonds safer. Government (sovereign) bonds are often treated as risk-free, though they aren't really.

$F$ is the face value, $c$ is the coupon rate, $C$ is each coupon payment, $T$ is the maturity, and $R$ is the redemption rate, so at the end I get back $RF$. A bond is "at par" when $R = 1$, meaning I get the full face value back. If coupons are paid twice a year, each one is half the annual amount.


__*Section 2: Zero-coupon bonds and their yield*__

A zero-coupon bond pays nothing until maturity and then pays the face value $F$ in one go. Treasury bills work like this. It sells for less than $F$ because I'm waiting to be paid, and the difference between the price and $F$ is effectively my interest. Its yield is just the simple annualised return.

$$\text{yield} = \frac{1}{T}\cdot\frac{F-P}{P}$$

__*Section 3: Fair price and no-arbitrage*__

An arbitrage is a strategy that costs nothing today, can't lose money, and might make some. We assume these don't exist ("no free lunches"). A ZCB therefore has to cost exactly $D(T)F$. If it were cheaper, I'd borrow the money, buy it, and pocket the difference at maturity. If it were dearer, I'd sell one, put enough in the bank to cover the payment, and keep the rest. A coupon bond is just a list of payments, so its fair price is each payment discounted back and added up.

$$\text{ZCB price} = D(T)F = e^{-rT}F, \qquad V = \sum_i D(t_i)C_i + D(t_n)RF$$

__*Section 4: Bond yield*__

A bond's yield is the IRR from Week 2: the single rate that makes paying the price today exactly worth the future cash flows. There's usually no formula for it once there are several payments, so you solve for it numerically, for example with trial and error, Goal Seek or Newton–Raphson. Price and yield move in opposite directions. A higher rate discounts the future payments more, so they're worth less today.

$$-V + \sum_i \frac{C_i}{(1+r)^{t_i}} + \frac{RF}{(1+r)^{t_n}} = 0$$


## My example
 What the letters mean
- $F$: the face value of the bond
- $c$: the coupon rate per year; $C$: each coupon payment
- $T$: the maturity (when the bond ends), in years
- $R$: the redemption rate, so the final repayment is $RF$
- $P$: the price of a zero-coupon bond
- $V$: the price (value) of a coupon bond
- $D(t)$: the discount factor, i.e. the value today of £1 paid at time $t$
- $r$: the interest rate (continuous in section 3, annual in section 4)
- $\beta$: the one-year discount factor, $\beta = \frac{1}{1+r}$

 Here's an imaginary scenario (had to change the vocabulary from "fake" to "imaginary" for variety's sake): 

I've got around £1,000 to invest and I'm looking at a 3-year company bond with a face value of £1,000, 6% coupons paid twice a year, and a redemption rate of 98%. The interest rate is 5% a year, continuously compounded. **What should I pay for it, and what return would I be getting?**


*Immunisation and market risk*
**Values:** liabilities of 20000 at $t = 3$ and 50000 at $t = 8$, $r_0 = 0.05$

$\text{NPV}_- = 20000e^{-0.15} + 50000e^{-0.4}$ = £17,214.16 + £33,516.00 = £50,730.16

If the company just keeps £50,730.16 in cash, it's balanced at 5% (zero order). But:
- if rates fall to 4%, the liabilities are worth £54,045.86, so it's £3,315.70 short
- if rates rise to 6%, it's £3,085.59 ahead

Zero order alone leaves it exposed to market risk.

*Delta, Gamma and Redington*
**Values:** assets = cash $Q$ plus a 10-year zero-coupon bond paying $P$

I want the NPV to be zero, the slope ($\Delta$) to be zero and the curvature ($\Gamma$) to be positive. Matching PVs gives the first condition, matching durations makes $\Delta = 0$, and checking convexity covers $\Gamma \ge 0$.

 *Duration*
**Values:** $\text{NPV}_- = 50730.16$, bond duration = 10, cash duration = 0

$\tau_- = \frac{3 \times 17214.16 + 8 \times 33516.00}{50730.16} = 6.30$ years

The bond's PV has to carry all the duration, since cash has none: $10 \times \text{PV}_{\text{bond}} = 6.30 \times 50730.16$, so the bond's PV is £31,977.05.
That means $P = 31977.05e^{0.5}$ = £52,721.24, and $Q = 50730.16 - 31977.05$ = £18,753.11.

*Convexity and immunising in practice*
**Values:** $c_-$ from the liabilities, $c_+$ from the bond (cash adds nothing)

$c_- = \frac{3^2 \times 17214.16 + 8^2 \times 33516.00}{50730.16} = 45.34$
$c_+ = \frac{10^2 \times 31977.05}{50730.16} = 63.03$

Since $c_+ \ge c_-$, the company is Redington immunised. Checking with the surplus $\text{NPV}_+ - \text{NPV}_-$:
- at 4%: +£47.36
- at 6%: +£42.57

It gains a little whichever way rates move. If the company could only buy 5-year bonds, this wouldn't work: any mix of cash and 5-year bonds has a duration of at most 5, which is short of the 6.30 needed.

**Overall**, the company should hold £18,753.11 in cash and buy a 10-year zero-coupon bond paying £52,721.24. Simply holding £50,730.16 in cash would leave it more than £3,000 short if rates fell by 1%.


### Exercise 1.2 (from Exercise Sheet 3)
*Question:  At 4% continuous, find the PV, duration, effective duration and convexity of 
(a) £1,000 at year 2 and £500 at year 3
(b) a liability of £1,500 at years 3 and 4.*

**Values:** $r = 0.04$ (continuous), so the effective duration equals the duration

**(a)** PVs: $1000e^{-0.08}$ = £923.12 and $500e^{-0.12}$ = £443.46, so PV = £1,366.58
- Duration and effective duration: $\tau = \nu = \frac{2(923.12) + 3(443.46)}{1366.58} = 2.32$ years
- Convexity: $c = \frac{2^2(923.12) + 3^2(443.46)}{1366.58} = 5.62$

**(b)** PVs: $1500e^{-0.12}$ = £1,330.38 and $1500e^{-0.16}$ = £1,278.22, so PV = £2,608.60
- Duration and effective duration: $\tau = \nu = \frac{3(1330.38) + 4(1278.22)}{2608.60} = 3.49$ years
- Convexity: $c = \frac{3^2(1330.38) + 4^2(1278.22)}{2608.60} = 12.43$

The durations are just under 2.5 and 3.5 years, the midpoints of the payment times, because the earlier payments are discounted less and so get more weight.


### Exercise 1.5 (from Exercise Sheet 3)
*Question:  Assets pay £2m at year 1 and £14m at year 2, liabilities are £9m at years 3 and 4, and the rate is 7.54%. (a) Check that the PVs are equal
(b) compare the durations
(c) find the profit or loss if the rate rises to 8%.*

**Values:** $\beta = \frac{1}{1.0754} = 0.930$, then $\beta = \frac{1}{1.08} = 0.926$ (in £m)

(a) Assets: $2\beta + 14\beta^2$ = 14.0, and liabilities: $9\beta^3 + 9\beta^4$ = 14.0. So they're equal to 3 s.f. 

(b) The assets pay out within 2 years, so their duration is at most 2. The liabilities come at 3–4 years, so their duration is at least 3. The durations don't match, so it isn't first-order immunised. When rates rise, the liabilities lose more value than the assets, so the company gains. When rates fall, it loses.

(c) At 8%: assets = £13.855m and liabilities = £13.760m, so the profit is £0.0948m = £94,800.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

