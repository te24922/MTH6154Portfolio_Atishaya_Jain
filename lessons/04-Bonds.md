# 4. Bonds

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


__*Section 2: Zero-coupon bonds (ZCB) and their yield*__

A zero-coupon bond pays nothing until maturity and then pays the face value $F$ in one go. Treasury bills work like this. It sells for less than $F$ because I'm waiting to be paid, and the difference between the price and $F$ is effectively my interest. Its yield is just the simple annualised return.

$$\text{yield} = \frac{1}{T}\cdot\frac{F-P}{P}$$

__*Section 3: Fair price and no-arbitrage*__

An arbitrage is a strategy that costs nothing today, can't lose money, and might make some. We assume these don't exist ("no free lunches"). A ZCB therefore has to cost exactly $D(T)F$. If it were cheaper, I'd borrow the money, buy it, and pocket the difference at maturity. If it were dearer, I'd sell one, put enough in the bank to cover the payment, and keep the rest. A coupon bond is just a list of payments, so its fair price is each payment discounted back and added up.

$$\text{ZCB price} = D(T)F = e^{-rT}F, \qquad V = \sum_i D(t_i)C_i + D(t_n)RF$$

This is also why the discount factor $D(t)$ is just the price of a ZCB that pays £1 at time $t$. Behind all of this is the law of one price: if two things pay out exactly the same in every situation, they must cost the same today.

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

*What a bond is*
**Values:** $F = 1000$, $c = 0.06$ (semi-annual), $T = 3$, $R = 0.98$

Each coupon is $\frac{0.06}{2} \times 1000$ = £30, paid at $t = 0.5, 1, \dots, 3$, which is 6 coupons.
The cash flows are:
- $-V$ at $t = 0$
- £30 at $t = 0.5, 1, 1.5, 2, 2.5$
- £30 + £980 = £1,010 at $t = 3$

It isn't at par, because I only get 98% of the face value back.

*Zero-coupon bonds and their yield*

**Values:** $F = 1000$, $P = 950$, $T = 1$

To compare, a 1-year Treasury bill pays £1,000 and costs £950.
$\text{yield} = \frac{1}{1}\cdot\frac{1000 - 950}{950} = 5.26\%$

I'm paying less than £1,000 because I have to wait a year. The £50 difference is my interest.

*Fair price and no-arbitrage*
   
**Values:** $r = 0.05$ (continuous), a 2-year ZCB with $F = 1000$ quoted at £895, then the coupon bond's cash flows from section 1

The fair price of the ZCB is $1000e^{-0.1}$ = £904.84, but it's quoted at £895, so it's too cheap:
1. Today, I borrow £895 and buy the bond. My net position is 0.
2. In 2 years, I receive £1,000 and repay $895e^{0.1}$ = £989.13.
3. That leaves £10.87 of risk-free profit, which is an arbitrage. So the price has to be £904.84.

If it were quoted too high, say at £915, I'd sell one and put £904.84 in the bank to cover the £1,000 I'd owe, keeping £10.16 today.

The coupon bond's fair price is:
$V = \sum_{k=1}^{5} 30e^{-0.05 \times 0.5k} + 1010e^{-0.15}$ = £1,008.56

**Bond yield*

**Values:** $V = 1008.56$, the cash flows from section 1, $\beta = \frac{1}{1+r}$

Solve $-1008.56 + 30(\beta^{0.5} + \beta + \beta^{1.5} + \beta^2 + \beta^{2.5}) + 1010\beta^3 = 0$ for $r$.
Using Goal Seek, the yield is $r = 5.127\%$. That's the same as $e^{0.05} - 1$, the 5% continuous rate written as an annual one. With a single rate and no risk of default, the yield is just the interest rate.

Pricing the same bond at different yields:
- at 4%: £1,039.37
- at 5%: £1,011.97
- at 6%: £985.58

As the yield goes up, the price goes down.

**Overall**, I'd pay no more than £1,008.56 for this bond. At that price I'd earn 5.127% a year, which is exactly the interest rate. If the market price were lower, the yield would be higher and the bond would be a better deal. In real life, a company bond should also pay a bit extra (a credit spread) to make up for the risk of default.


Exercise 1.2 (from Exercise Sheet 3)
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

## Solved exercises

**Exercise 1.1 (from Exercise Sheet 4)**
Exercise 2 (Sheet 3)
*Question:** Write down the cash flows of a 3-year bond with face value £200,000, semi-annual coupons at 6% a year, redeemable at par.:* 
**Values:** $F = 200000$, $c = 0.06$ (semi-annual), $T = 3$, $R = 1$

Each coupon is $\frac{0.06}{2} \times 200000$ = £6,000, paid at $t = 0.5, 1, 1.5, 2, 2.5, 3$. At par, the final payment is the full £200,000.

Cash flows at $t = 0.5, 1, \dots, 3$: (£6,000, £6,000, £6,000, £6,000, £6,000, £206,000)

(mostly just calculator work here)

**Exercise 1.7 (Sheet 4)**
*Question:* Unit zero-coupon bonds maturing at 0.5, 1, 1.5 and 2 years are priced at 0.95, 0.92, 0.86 and 0.84. What are these numbers also called? Find the no-arbitrage price of a 2-year bond with face value £500,000, semi-annual coupons at 4% a year, and no redemption payment.* 

**Values:** $D(0.5) = 0.95$, $D(1) = 0.92$, $D(1.5) = 0.86$, $D(2) = 0.84$, $F = 500000$, $c = 0.04$ (semi-annual), $R = 0$

The prices of £1 zero-coupon bonds are the discount factors $D(t)$.

Each coupon is $\frac{0.04}{2} \times 500000$ = £10,000, paid at $t = 0.5, 1, 1.5, 2$, with nothing repaid at the end.

$V = 10000(0.95 + 0.92 + 0.86 + 0.84) = 10000 \times 3.57$ = £35,700

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

