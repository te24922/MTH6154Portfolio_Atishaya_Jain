# 1. Interest rates

[Back to contents](../README.md)

## Summary

*This week covers five concepts when talking about Interest Rates*

+**Returns and annualised rates**+

**Simple vs compound interest**

**Effective rate (APR) and continuous compounding**

**The yield curve**

**Inflation and the real rate**


__*Returns and annualised rates*__

An interest rate is how much your money grows over a period. The return as a percentage of what you put in is $R = \frac{P_1 - P_0}{P_0}$. Dividing by the time in years gives $r = \frac{R}{T}$, a yearly rate you can use to compare deals of any length.

__*Simple vs compound interest*__

Simple interest is only paid on the original amount, $P_t = P_0(1 + rt)$. Compound interest also pays interest on the interest you've already earned, $P_t = P_0\left(1 + \frac{r}{n}\right)^{nt}$, so it always grows faster.

__*Effective rate (APR) and continuous compounding*__

The effective rate is what you actually earn over a year once you count how often interest is added: $r_{\text{eff}} = \left(1 + \frac{r}{n}\right)^n - 1$. Compounding more often raises it because interest starts earning interest sooner, but the gains level off. The limit is continuous compounding, $P_t = P_0 e^{rt}$.

__*The yield curve*__

Rates change over time, so $\bar r(t) = \frac{1}{t}\int_0^t r(s)\,ds$ is the average rate from now up to time $t$. Plotting $\bar r(t)$ against how long you invest for gives the yield curve.

__*Inflation and the real rate*__

Inflation pushes prices up, so having more pounds doesn't always mean you can buy more. The real rate shows how much your buying power actually grows: $r_{\text{real}} = \frac{1 + r}{1 + i} - 1 \approx r - i$.

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
