# 4. Bonds
 
[Back to contents](../README.md)
 
## Summary
 
*This week covers four concepts when talking about Bonds*
 
**What is a bond**
 
**Zero-coupon bonds and their yield**
 
**Fair price and no-arbitrage**
 
**Bond yield**
 
____________________________________________________________________________________________________________________________________________________________________________________________________________________________
 
__*Section 1: What is a bond?*__
 
A bond is a loan to a company or government. I pay now and get fixed payments back later, and if the company defaults bondholders get paid before shareholders. Each coupon is $C$, and at maturity $T$ I get back $RF$, which is the face value $F$ times the redemption rate $R$ ("at par" means $R = 1$).
 
__*Section 2: Zero-coupon bonds (ZCB) and their yield*__
 
A zero-coupon bond pays nothing until maturity, then pays $F$. It costs less than $F$ because you have to wait, and its yield is $\frac{1}{T}\cdot\frac{F-P}{P}$.
 
__*Section 3: Fair price and no-arbitrage*__
 
An arbitrage costs nothing, can't lose and might make money, and we assume they don't exist. So a ZCB has to cost $D(T)F = e^{-rT}F$, and a coupon bond is worth each payment discounted and added up, $V = \sum_i D(t_i)C_i + D(t_n)RF$. This also means $D(t)$ is just the price of a ZCB paying £1 at time $t$.
 
__*Section 4: Bond yield*__
 
The yield is the IRR from Week 2, the rate that solves $-V + \sum_i \frac{C_i}{(1+r)^{t_i}} + \frac{RF}{(1+r)^{t_n}} = 0$. There's usually no formula so you solve it numerically, e.g. with Goal Seek. When the yield goes up the price goes down.
 
## My example
What the letters mean
- $F$: face value of the bond
- $c$: coupon rate per year, $C$: each coupon payment
- $T$: maturity, in years
- $R$: redemption rate, so the final repayment is $RF$
- $P$: price of a zero-coupon bond
- $V$: price of a coupon bond
- $D(t)$: the discount factor, what £1 at time $t$ is worth today
- $r$: the interest rate (continuous in section 3, annual in section 4)
- $\beta$: the one year discount factor, $\beta = \frac{1}{1+r}$
 
I've got about £1,000 to invest and I'm looking at a 3-year company bond with face value £1,000, 6% coupons paid twice a year and a redemption rate of 98%. Interest is 5% a year compounded continuously. **What should I pay for it, and what return would I get?**
 
__*What is a bond*__
**Values:** $F = 1000$, $c = 0.06$ (semi-annual), $T = 3$, $R = 0.98$
 
Each coupon is $\frac{0.06}{2} \times 1000$ = £30, so 6 coupons at $t = 0.5, 1, \dots, 3$. The cash flows are:
- $-V$ at $t = 0$
- £30 at $t = 0.5, 1, 1.5, 2, 2.5$
- £30 + £980 = £1,010 at $t = 3$
 
It's not at par since I only get 98% back.
 
__*Zero-coupon bonds and their yield*__
**Values:** $F = 1000$, $P = 950$, $T = 1$
 
To compare, a 1-year Treasury bill pays £1,000 and costs £950.
$\text{yield} = \frac{1}{1}\cdot\frac{1000 - 950}{950} = 5.26\%$
 
__*Fair price and no-arbitrage*__
**Values:** $r = 0.05$ (continuous), a 2-year ZCB with $F = 1000$ quoted at £895
 
The fair price is $1000e^{-0.1}$ = £904.84, so £895 is too cheap:
1. Borrow £895 today and buy the bond, net cost 0
2. In 2 years get £1,000 and repay $895e^{0.1}$ = £989.13
3. £10.87 profit with no risk, which is an arbitrage, so the price has to be £904.84
 
If it was quoted too high, say £915, I'd sell one and put £904.84 in the bank to cover the £1,000, keeping £10.16 today.
 
For my coupon bond:
$V = \sum_{k=1}^{5} 30e^{-0.05 \times 0.5k} + 1010e^{-0.15}$ = £1,008.56
 
__*Bond yield*__
**Values:** $V = 1008.56$, cash flows from above, $\beta = \frac{1}{1+r}$
 
Solving $-1008.56 + 30(\beta^{0.5} + \beta + \beta^{1.5} + \beta^2 + \beta^{2.5}) + 1010\beta^3 = 0$ with Goal Seek gives $r = 5.127\%$. That's just $e^{0.05} - 1$, the 5% continuous rate as an annual one, which makes sense with one rate and no default risk.
 
Pricing it at different yields:
- 4%: £1,039.37
- 5%: £1,011.97
- 6%: £985.58
 
So higher yield, lower price.
 
**Overall**, I'd pay no more than £1,008.56, which gets me 5.127% a year. If the market price was lower I'd get a higher yield. A real company bond should also pay a bit extra (a credit spread) for the risk of default.
 
## Solved exercises
 
### Exercise 1.1 (from Exercise Sheet 4)
*Question: Write down the cash flows of a 3-year bond with face value £200,000, semi-annual coupons at 6% a year, redeemable at par.*
 
**Values:** $F = 200000$, $c = 0.06$ (semi-annual), $T = 3$, $R = 1$
 
Each coupon is $\frac{0.06}{2} \times 200000$ = £6,000 at $t = 0.5, 1, \dots, 3$, and at par the last payment includes the full £200,000.
 
Cash flows: (£6,000, £6,000, £6,000, £6,000, £6,000, £206,000)
 
### Exercise 1.7 (from Exercise Sheet 4)
*Question: Unit zero-coupon bonds maturing at 0.5, 1, 1.5 and 2 years are priced at 0.95, 0.92, 0.86 and 0.84. What are these numbers also called? Find the no-arbitrage price of a 2-year bond with face value £500,000, semi-annual coupons at 4% a year, and no redemption payment.*
 
**Values:** $D(0.5) = 0.95$, $D(1) = 0.92$, $D(1.5) = 0.86$, $D(2) = 0.84$, $F = 500000$, $c = 0.04$ (semi-annual), $R = 0$
 
They're the discount factors $D(t)$.
 
Each coupon is $\frac{0.04}{2} \times 500000$ = £10,000 at $t = 0.5, 1, 1.5, 2$, with nothing at the end.
 
$V = 10000(0.95 + 0.92 + 0.86 + 0.84) = 10000 \times 3.57$ = £35,700

## Spreadsheet

[04-Bonds.xlsx](../spreadsheets/04-Bonds.xlsx):
Uses Exercise 10 from Sheet 4, a £100 bond with 8% coupons paid twice a year and 7 years left, where the next coupon is in 8 days but I don't get it. Change the inputs in B6:B11. The table from row 20 lists each payment's time, cash flow, discount factor and PV, and B17 adds them up to the price (£111.68 at a 6% yield). G6:H14 reprice the bond at yields from 2% to 10%, and the price falls from £139.03 to £91.02, so you can see price and yield move opposite ways. The table has room for 40 payments.
