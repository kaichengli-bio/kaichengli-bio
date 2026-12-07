# Hi, I'm Kaicheng

UC Berkeley, class of 2030. Integrative Biology and Economics. I'm interested in where biology, capital and strategy meet: how biotech assets get valued, financed and decided on.

I build small, tested projects that answer one question each, show their assumptions, and say where they could be wrong.

## Projects

**[backtest-overfitting-lab](https://github.com/kaicheng042008-sudo/backtest-overfitting-lab)**
Is a backtest result real, or did I just search until something looked good? Implements the Deflated Sharpe Ratio, Probability of Backtest Overfitting, a placebo test and a look-ahead demo, then repeats each experiment to measure how often it works. On 200 skill-free universes the naive test is fooled 100% of the time and the deflated test 0%, but the deflated test also misses most moderate real edges, and the README says so.

**[biotech-rnpv-valuation](https://github.com/kaicheng042008-sudo/biotech-rnpv-valuation)**
A risk-adjusted NPV model for one drug, Immunome's varegacestat (FDA decision date Apr 28, 2027). Every fact links to a source; every judgment call is labelled an assumption with a range. Includes a tornado chart and a Monte Carlo run. Base case $320M, with a wide range (P10 to P90: -$18M to $512M).

**[fib4-nhanes](https://github.com/kaicheng042008-sudo/fib4-nhanes)**
Does the FIB-4 blood score catch liver stiffness in US adults with diabetes? A survey-weighted analysis of public NHANES data. FIB-4 was a weak discriminator (AUROC about 0.58) and missed most people with elevated stiffness on FibroScan. A replication-style study, not new science.

## How I work

Design, judgment and validation decisions are mine. Implementation is AI-assisted, and each repo's tests check the code against hand-computed values rather than trusting it. Nothing here is investment advice.
