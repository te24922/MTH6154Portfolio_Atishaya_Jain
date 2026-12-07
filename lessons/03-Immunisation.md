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

Immunisation is about making sure my assets still cover my liabilities even if interest rates move. Zero order, $\text{NPV}(r_0) = 0$, only means I'm balanced at today's rate. As soon as rates change, the present values change and I could end up short. This is the market risk from Week 2. Immunisation is how you protect against it.

$$\text{NPV}(r_0) = 0$$

__*Section 2: Delta, Gamma and Redington*__

Delta, $\Delta = \text{NPV}'(r_0)$, is the slope, so it tells me how much I gain or lose when rates move a little. Gamma, $\Gamma = \text{NPV}''(r_0)$, is the curvature. If it's positive, the NPV curve bends upwards. Redington immunisation needs all three conditions: the NPV is zero, the slope is flat and the curve bends up. Together they mean the NPV touches zero at $r_0$ and sits above zero either side of it, so a small move in rates, up or down, can't lose me money. It only works near $r_0$, though. A big move can take you far enough along the curve that the NPV turns negative.

$$\text{NPV}(r_0) = 0, \qquad \text{NPV}'(r_0) = 0, \qquad \text{NPV}''(r_0) \ge 0$$

__*Section 3: Duration*__

Duration is the average time until I get paid, where each payment time is weighted by that payment's present value. With continuous rates it's linked to Delta by $\tau = -\text{NPV}'/\text{NPV}$, so it measures how sensitive the value is to rates. Longer duration means more rate risk. If you use an annual rate instead, you get the effective duration $\tau/(1+r)$.

$$\tau = \frac{\sum t_i C_i e^{-rt_i}}{\sum C_i e^{-rt_i}} = -\frac{\text{NPV}'}{\text{NPV}}, \qquad \tau_{\text{eff}} = \frac{\tau}{1+r}$$

__*Section 4: Convexity and immunising in practice*__

Convexity is the same weighted average, but of $t^2$ instead of $t$, so it measures how spread out the payments are. Redington then becomes three simple checks: assets and liabilities have the same PV, the same duration, and the assets have at least as much convexity. You can't immunise long liabilities using only short-dated assets, because a mix of short assets can never have a long enough duration to match.

$$c = \frac{\sum t_i^2 C_i e^{-rt_i}}{\sum C_i e^{-rt_i}}, \qquad \text{NPV}_+ = \text{NPV}_-, \quad \tau_+ = \tau_-, \quad c_+ \ge c_-$$

This is for continuous rates. With an annual rate the convexity picks up an extra factor, $c = \frac{\sum t_i(t_i+1)C_i(1+r)^{-t_i}}{\sum C_i(1+r)^{-t_i}} \times (1+r)^{-2}$, but the Redington check works the same way.


## My example
 What the letters mean
- $`\text{NPV}_+`$, $`\text{NPV}_-`$: the present values of the assets and of the liabilities
- $r_0$: today's interest rate (continuously compounded)
- $\Delta$, $\Gamma$: the first and second derivatives of the NPV at $r_0$
- $\tau_+$, $\tau_-$: the durations of the assets and of the liabilities
- $c_+$, $c_-$: the convexities of the assets and of the liabilities
- $Q$: the amount held in cash today
- $P$: the face value of the zero-coupon bond (what it pays at maturity)

 Here's another fake scenario because I'm grand: 

 A company has to pay £20,000 in 3 years and £50,000 in 8 years. The rate is 5%, compounded continuously. **How should it invest today so that it can always cover these payments, even if rates move?**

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
