# 1. Interest rates

[Back to contents](../README.md)

## Summary

*This week covers five concepts when talking about Interest Rates*

**Returns and annualised rates**

**Simple vs compound interest**

**Effective rate (APR) and continuous compounding**

**The yield curve**

**Inflation and the real rate**

____________________________________________________________________________________________________________________________________________________________________________________________________________________________

__*Section 1: Returns and annualised rates*__

An interest rate is how much your money grows over a period. The return as a percentage of what you put in is $R = \frac{P_1 - P_0}{P_0}$. Dividing by the time in years gives $r = \frac{R}{T}$, a yearly rate you can use to compare deals of any length.

__*Section 2: Simple vs compound interest*__

Simple interest is only paid on the original amount, $P_t = P_0(1 + rt)$. Compound interest also pays interest on the interest you've already earned, $P_t = P_0\left(1 + \frac{r}{n}\right)^{nt}$, so it always grows faster.

__*Section 3: Effective rate (APR) and continuous compounding*__

The effective rate is what you actually earn over a year once you count how often interest is added: $r_{\text{eff}} = \left(1 + \frac{r}{n}\right)^n - 1$. Compounding more often raises it because interest starts earning interest sooner, but the gains level off. The limit is continuous compounding, $P_t = P_0 e^{rt}$.

__*Section 4: The yield curve*__

Rates change over time, so $\bar r(t) = \frac{1}{t}\int_0^t r(s)\,ds$ is the average rate from now up to time $t$. Plotting $\bar r(t)$ against how long you invest for gives the yield curve.

__*Section 5: Inflation and the real rate*__

Inflation pushes prices up, so having more pounds doesn't always mean you can buy more. The real rate shows how much your buying power actually grows: $r_{\text{real}} = \frac{1 + r}{1 + i} - 1 \approx r - i$.

## My example
What the letters mean
- $P_0$: the amount I put in at the start (the principal)
- $P_1$: the amount I get back at the end of the investment
- $P_t$: how much money I have at time $t$
- $T$: how long the investment lasts, in years
- $t$: time, in years
- $R$: the percentage return, i.e. how much I gained as a fraction of what I put in
- $r$: the nominal interest rate per year (the advertised rate)
- $n$: how many times a year interest is added (e.g. $n = 12$ for monthly)
- $r_{\text{eff}}$: the effective rate, i.e. what I actually earn over a year once compounding is counted
- $e$: the number $e \approx 2.718$, which comes up with continuous compounding
- $r(t)$: the interest rate at time $t$, for when the rate changes over time
- $\bar r(t)$: the average rate from now up to time $t$ (this is the yield curve)
- $s$: just the variable I'm integrating over inside $\bar r(t)$, standing for each moment between $0$ and $t$
- $i$: the inflation rate per year
- $r_{\text{real}}$: the real interest rate, i.e. how much my buying power actually grows

To put these ideas into practise and understand them better, a practise question would help. **Let's say I saved £3,000 and want to leave it somewhere for 2 years.** I've got three banks to choose from 
- **Bank A:** "Put in £3,000, get £3,300 back after 2 years"
- **Bank B:** 4.8% a year, compounded monthly
- **Bank C:** 4.75% a year, compounded continuously

 How am I going to choose the bank that's best for me? 

__*Returns and annualised rates*__
**Starting values:** $P_0 = 3000$, $P_1 = 3300$, $T= 2$ years

$R = \frac{3300 - 3000}{3000} = 10\%$, so Bank A's simple annualised rate is $r = \frac{10\%}{2} = 5\%$.

At first glance, Bank A's 5% looks like the best deal of the three

__*Simple vs compound interest*__
**Values:** $P_0 = 3000$, $r = 0.048$, $t = 2$ years, $n = 12$

If Bank B only paid simple interest: $3000(1 + 0.048 \times 2)$ = £3,288.00
With monthly compounding: $3000\left(1 + \frac{0.048}{12}\right)^{24}$ = £3,301.64

Compounding me earns me an extra £13.64, because I'm earning interest on my interest, so Bank B now beats Bank A's £3,300, even if 5% > 4.8%

__*Effective rate (APR) and continuous compounding*__
**Values:** $r_A = 5\%$ simple over 2 years, $r_B = 0.048$ with $n = 12$, $r_C = 0.0475$ continuous

- Bank A: $r_{\text{eff}} = (1.10)^{1/2} - 1 = 4.881\%$
- Bank B: $r_{\text{eff}} = \left(1 + \frac{0.048}{12}\right)^{12} - 1 = 4.907\%$
- Bank C: $r_{\text{eff}} = e^{0.0475} - 1 = 4.864\%$, giving $3000e^{0.0475 \times 2}$ = £3,298.98

Once all three have their effective rates figured out Bank B comes out on top. Bank C compounds as often as possible but the rate is too low to make up for it. Bank A's 5% is also really only 4.881%

__*The yield curve*__
**Values:** $r(t) = 0.05 - 0.004t$, $P_0 = 3000$, $t = 2$ years

A fourth bank, **Bank D**, offers a variable rate that starts at 5% but is expected to fall as the base rate comes down
$\bar r(t) = \frac{1}{t}\int_0^t (0.05 - 0.004s)\,ds = 0.05 - 0.002t$

The yeld curve slopes downwards so the longer I leave the money, the lower my average rate. Over 2 years $\bar r(2) = 4.6\%$, and I'd end up with $3000e^{0.046 \times 2}$ = £3,289.10. It starts at the highest rate but ends up the worst of the four. 


__*Inflation and the real rate*__
**Values:** $r_{\text{eff}} = 0.04907$ (Bank B), $i = 0.03$

$r_{\text{real}} = \frac{1.04907}{1.03} - 1 = 1.85\%$ (the shortcut $4.907\% - 3\% = 1.91\%$ is close)

In today's money, Bank B's £3,301.64 is worth $\frac{3301.64}{1.03^2}$ = £3,112.12. So I'm about £300 better off in pounds but only about £112 better off in what I can actually buy.

**Overall**, I'd go with Bank B. It has the highest effective rate and a fixed rate protects me from falling rates in Bank D's yield curve. 
## Solved exercises

### Exercise 1.3 (from Exercise Sheet 1)
*Question:£P is deposited with interest continuously compounded at rate $r(t)$.
Write down 
(a) the yield curve $\bar r(t)$
(b) the bank balance at time $t$.*

(a)$\bar r(t) = \frac{1}{t}\int_0^t r(s)\,ds$, which is the average rate from now up to time $t$.
(b) $P_t = P\exp\left(\int_0^t r(s)\,ds\right) = P e^{\bar r(t)\,t}$, so the balance grows as if it earned the average rate the whole time.

### Exercise 1.6 (from Exercise Sheet 1)
*Question:Credit card A charges 23.4% compounded daily, B charges 23.5% compounded monthly, and C charges 24.2% compounded annually. Which is the best deal?.*

- Company A: $r_{\text{eff}} = \left(1 + \frac{0.234}{365}\right)^{365} - 1$ = 26.35%
- Company B: $r_{\text{eff}} = \left(1 + \frac{0.235}{12}\right)^{12} - 1$ = 26.20%
- Company C: $r_{\text{eff}} = 24.2\%$ (compounded once a year, so the effective rate is the same as the nominal rate)

**Answer:** Company C is the best deal. As the borrower I want the lowest effective rate, and C's 24.2% is the lowest even though its advertised rate is the highest. A has the lowest advertised rate but compounds daily, which makes it the most expensive.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx):
Uses Exercise 1 from Sheet 1. Change the principal, nominal rate, years, inflation and target in B6:B10. Rows 13–16 show the balance, effective rate, real rate and years to reach the target for annual, semi-annual, monthly and continuous compounding, and rows 21–27 show the balance every half year. The thing to look at is how close the four rows are: compounding more often helps but levels off quickly, and with 2% inflation the 3% rate is only about 1% in real terms.
 
