# 3. Immunisation
 
[Back to contents](../README.md)
 
## Summary
 
*This week covers four concepts when talking about Immunisation*
 
**Immunisation and market risk**
 
**Delta, Gamma and Redington**
 
**Duration**
 
**Convexity and immunising in practice**
 
____________________________________________________________________________________________________________________________________________________________________________________________________________________________
 
__*Section 1: Immunisation and market risk*__
 
Having $\text{NPV}(r_0) = 0$ means assets cover liabilities at today's rate, but if rates move you could end up short. That's the market risk from Week 2, and immunisation is how you protect against it.
 
__*Section 2: Delta, Gamma and Redington*__
 
Delta, $\Delta = \text{NPV}'(r_0)$, is how much the NPV changes when rates move a bit, and Gamma, $\Gamma = \text{NPV}''(r_0)$, is the curvature. Redington immunisation needs $\text{NPV}(r_0) = 0$, $\text{NPV}'(r_0) = 0$ and $\text{NPV}''(r_0) \ge 0$, so small rate moves either way can't lose money. It only works for small moves though.
 
__*Section 3: Duration*__
 
Duration is the average time until each payment, weighted by present value: $\tau = \frac{\sum t_i C_i e^{-rt_i}}{\sum C_i e^{-rt_i}} = -\frac{\text{NPV}'}{\text{NPV}}$. Longer duration means more rate risk. With an annual rate the effective duration is $\frac{\tau}{1+r}$.
 
__*Section 4: Convexity and immunising in practice*__
 
Convexity is the same idea with $t^2$, $c = \frac{\sum t_i^2 C_i e^{-rt_i}}{\sum C_i e^{-rt_i}}$. Redington then just means $\text{NPV}_+ = \text{NPV}_-$, $\tau_+ = \tau_-$ and $c_+ \ge c_-$. Short assets can't immunise long liabilities because their duration is never long enough.
 
With an annual rate the convexity is $c = \frac{\sum t_i(t_i+1)C_i(1+r)^{-t_i}}{\sum C_i(1+r)^{-t_i}} \times (1+r)^{-2}$ instead, but the checks are the same.
 
## My example
What the letters mean
- $\text{NPV}_+$, $\text{NPV}_-$: present value of the assets and of the liabilities
- $r_0$: today's interest rate (continuously compounded)
- $\Delta$, $\Gamma$: first and second derivatives of the NPV at $r_0$
- $\tau_+$, $\tau_-$: duration of the assets and of the liabilities
- $c_+$, $c_-$: convexity of the assets and of the liabilities
- $Q$: the amount held in cash today
- $P$: what the zero-coupon bond pays at maturity
 
A company has to pay £20,000 in 3 years and £50,000 in 8 years. The rate is 5% compounded continuously. **How should it invest today so it can still pay even if rates move?**
 
__*Immunisation and market risk*__
**Values:** liabilities of 20000 at $t = 3$ and 50000 at $t = 8$, $r_0 = 0.05$
 
$\text{NPV}_- = 20000e^{-0.15} + 50000e^{-0.4}$ = £17,214.16 + £33,516.00 = £50,730.16
 
Just holding £50,730.16 in cash is balanced at 5%, but:
- at 4% the liabilities are worth £54,045.86, so it's £3,315.70 short
- at 6% it's £3,085.59 ahead
 
So cash on its own isn't safe.
 
__*Delta, Gamma and Redington*__
**Values:** assets = cash $Q$ plus a 10-year zero-coupon bond paying $P$
 
Matching PVs gives NPV = 0, matching durations gives $\Delta = 0$, and checking convexity covers $\Gamma \ge 0$.
 
__*Duration*__
**Values:** $\text{NPV}_- = 50730.16$, bond duration = 10, cash duration = 0
 
$\tau_- = \frac{3 \times 17214.16 + 8 \times 33516.00}{50730.16} = 6.30$ years
 
Cash has no duration so the bond has to cover it all: $10 \times \text{PV}_{\text{bond}} = 6.30 \times 50730.16$, so the bond's PV is £31,977.05.
$P = 31977.05e^{0.5}$ = £52,721.24 and $Q = 50730.16 - 31977.05$ = £18,753.11
 
__*Convexity and immunising in practice*__
**Values:** $c_-$ from the liabilities, $c_+$ from the bond (cash adds nothing)
 
$c_- = \frac{3^2 \times 17214.16 + 8^2 \times 33516.00}{50730.16} = 45.34$
$c_+ = \frac{10^2 \times 31977.05}{50730.16} = 63.03$
 
$c_+ \ge c_-$ so it's Redington immunised. The surplus $\text{NPV}_+ - \text{NPV}_-$ is +£47.36 at 4% and +£42.57 at 6%, so it gains a bit either way.
 
With only 5-year bonds this wouldn't work, since cash and 5-year bonds can't get a duration above 5 and it needs 6.30.
 
**Overall**, the company should hold £18,753.11 in cash and buy a 10-year zero-coupon bond paying £52,721.24. Just holding £50,730.16 in cash would leave it over £3,000 short if rates fell by 1%.
 
## Solved exercises
 
### Exercise 1.2 (from Exercise Sheet 3)
*Question: At 4% continuous, find the PV, duration, effective duration and convexity of (a) £1,000 at year 2 and £500 at year 3, (b) a liability of £1,500 at years 3 and 4.*
 
**Values:** $r = 0.04$ (continuous), so the effective duration equals the duration
 
**(a)** PVs: $1000e^{-0.08}$ = £923.12 and $500e^{-0.12}$ = £443.46, so PV = £1,366.58
- Duration: $\tau = \nu = \frac{2(923.12) + 3(443.46)}{1366.58} = 2.32$ years
- Convexity: $c = \frac{2^2(923.12) + 3^2(443.46)}{1366.58} = 5.62$
 
**(b)** PVs: $1500e^{-0.12}$ = £1,330.38 and $1500e^{-0.16}$ = £1,278.22, so PV = £2,608.60
- Duration: $\tau = \nu = \frac{3(1330.38) + 4(1278.22)}{2608.60} = 3.49$ years
- Convexity: $c = \frac{3^2(1330.38) + 4^2(1278.22)}{2608.60} = 12.43$
 
In (b) the payments are equal, so the duration is just under 3.5 because the earlier one is discounted less. In (a) it's well under 2.5 mainly because the year 2 payment is twice as big.
 
### Exercise 1.5 (from Exercise Sheet 3)
*Question: Assets pay £2m at year 1 and £14m at year 2, liabilities are £9m at years 3 and 4, and the rate is 7.54%. (a) Check that the PVs are equal, (b) compare the durations, (c) find the profit or loss if the rate rises to 8%.*
 
**Values:** $\beta = \frac{1}{1.0754} = 0.930$, then $\beta = \frac{1}{1.08} = 0.926$ (in £m)
 
(a) Assets: $2\beta + 14\beta^2$ = 14.0 and liabilities: $9\beta^3 + 9\beta^4$ = 14.0, so they're equal to 3 s.f.
 
(b) The assets all come within 2 years so their duration is at most 2, and the liabilities are at 3–4 years so theirs is at least 3. They don't match, so it isn't immunised. If rates go up the liabilities lose more value than the assets and the company gains, if rates go down it loses.
 
(c) At 8%: assets = £13.855m and liabilities = £13.760m, so the profit is £0.0948m = £94,800.

## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx): 
Uses Exercise 3 from Sheet 3, liabilities of £20m at 10 years and £40m at 15 years at 7% continuous, covered with cash and a 25-year zero-coupon bond. Change the rate and bond maturity in B6:B7, or the liabilities in B10:C11. B15:B23 give the PV, duration, convexity, how much to put in the bond and in cash, and whether it's Redington immunised. Rows 26–42 show the surplus at rates from 3% to 11%: it's zero at 7% and positive either side. If you make the bond shorter than the liabilities' duration, the cash goes negative and B23 says it isn't possible.
